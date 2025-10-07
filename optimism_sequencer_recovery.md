# Optimism Sequencer Recovery Guide

## ภาพรวม

เอกสารนี้อธิบายกลไกและขั้นตอนการกู้คืนเมื่อ Optimism Sequencer หยุดทำงานเป็นเวลานาน โดยเฉพาะเมื่อเกิน Sequencer Window

## พารามิเตอร์สำคัญ

### 1. Block Time
- **ค่าที่ใช้**: 2 วินาที
- Sequencer สร้าง L2 block ทุกๆ 2 วินาทีอย่างต่อเนื่อง แม้ว่า block จะว่างเปล่า

### 2. Max Sequencer Drift
- **ค่าที่ใช้**: 30 นาที (1,800 วินาที หรือ 150 blocks)
- ระยะเวลาสูงสุดที่ timestamp ของ L2 block สามารถ "drift" ไปข้างหน้าจาก L1 timestamp

### 3. Sequencer Window
- **ค่าที่ใช้**: 12 ชั่วโมง (default)
- ระยะเวลาสูงสุดที่ transactions จะถูกรอก่อน chain จะ reorg อัตโนมัติ
- อาจแตกต่างกันในแต่ละ OP Stack chain

---

## สถานการณ์ที่เกิดขึ้นเมื่อ Sequencer หยุดทำงาน

### กรณีที่ 1: หยุดไม่เกิน 30 นาที
- ✅ Sequencer สามารถกลับมาทำงานต่อได้ปกติ
- ✅ สร้าง block ต่อจาก timestamp เดิม (อาจเป็น timestamp ในอดีต)
- ⚠️ ต้องสร้าง block เพื่อ "catch up" กับ L1

### กรณีที่ 2: หยุดนาน 30 นาที - 12 ชั่วโมง
- ⚠️ เริ่มมีปัญหาเรื่อง drift constraint
- ⚠️ อาจต้องมีการ reorg เล็กน้อย
- ✅ Chain ยังทำงานได้

### กรณีที่ 3: หยุดเกิน 12 ชั่วโมง (Sequencer Window Expiration)
- ❌ เกิด **Automatic Chain Reorganization** ขนาดใหญ่
- ❌ Unsafe blocks ทั้งหมดในช่วงนั้นถูก revert
- ⚠️ ระบบสร้าง **Empty Blocks** แทน (มีแต่ deposits)
- ❌ User transactions ใน mempool จะหายไป
- 🔧 ต้องใช้การแทรกแซงแบบ manual เพื่อกู้คืน

---

## ปัญหาที่เกิดขึ้นหลัง Sequencer Window Expiration

### 1. Chain Reorg ใหญ่
- op-node เริ่มสร้าง empty blocks อัตโนมัติ
- Safe head ถูก advance ด้วย empty blocks
- Chain เกิด reorganization

### 2. Batch Submission Loop ปัญหา
เมื่อ op-batcher กลับมาทำงาน batches ใหม่มักจะถูก drop เพราะ:

**กรณี Non-empty Blocks:**
- Blocks ไม่ใช่ canonical blocks หลังจากมี empty blocks แล้ว
- Batch จะถูกปฏิเสธ

**กรณี Span Batch:**
- Block แรกของ span batch เกิน sequence window ไปแล้ว
- ทั้ง span batch จะถูก drop ทิ้ง

### 3. Continuous Failed Recovery Cycle
1. op-node สร้าง empty blocks
2. Sequencer สร้าง blocks ใหม่หลัง empty blocks
3. op-batcher พยายาม submit batch จาก safe head ปัจจุบัน
4. ระหว่างนั้น op-node สร้าง empty blocks ใหม่อีก → reorg อีกครั้ง
5. Batch ใหม่ถูก drop
6. วนกลับไปที่ข้อ 1

---

## ขั้นตอนการกู้คืนแบบ Manual

### Step 1: Block User Transaction Submissions
```bash
# หยุดรับ transactions จาก users ชั่วคราว
# วิธีการขึ้นอยู่กับ infrastructure ของแต่ละ chain
# เช่น: ปิด RPC endpoint หรือใช้ rate limiting
```

**เหตุผล:** ป้องกันไม่ให้มี transaction ใหม่เข้ามาระหว่างกระบวนการกู้คืน

### Step 2: Empty Sequencer TX Pool
```bash
# Clear mempool ของ sequencer
# วิธีการขึ้นอยู่กับ op-geth configuration
# อาจต้อง restart sequencer node
```

**เหตุผล:** Transactions เหล่านั้นไม่สามารถถูก batch ได้อย่างถูกต้องหลังจาก reorg

### Step 3: Configure op-batcher เป็น Singular Batch Mode

#### ใช้ CLI Flag:
```bash
op-batcher \
  --batch-type=0 \
  --l1-eth-rpc=<L1_RPC_URL> \
  --l2-eth-rpc=<L2_RPC_URL> \
  --rollup-rpc=<ROLLUP_RPC_URL> \
  # ... other required flags
```

#### ใช้ Environment Variable:
```bash
export OP_BATCHER_BATCH_TYPE=0

# Start op-batcher
op-batcher # ... with other flags
```

#### Docker Compose Example:
```yaml
services:
  op-batcher:
    image: us-docker.pkg.dev/oplabs-tools-artifacts/images/op-batcher:latest
    environment:
      - OP_BATCHER_BATCH_TYPE=0
      - OP_BATCHER_L1_ETH_RPC=${L1_RPC_URL}
      - OP_BATCHER_L2_ETH_RPC=${L2_RPC_URL}
      - OP_BATCHER_ROLLUP_RPC=${ROLLUP_RPC_URL}
      # ... other environment variables
```

**เหตุผล:** 
- Singular batch (batch-type=0) ส่ง batch ทีละ block
- ป้องกัน span batch ที่มี block แรกเกิน sequence window จากการถูก drop ทั้ง batch

### Step 4: Monitor Chain Derivation Recovery

```bash
# ตรวจสอบ sync status
curl -X POST -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"optimism_syncStatus","params":[],"id":1}' \
  <ROLLUP_RPC_URL>

# ตรวจสอบว่า safe head ทันกับ unsafe head แล้วหรือยัง
```

**รอจนกว่า:**
- Chain derivation กลับมาเป็นปกติ
- Safe head ทันกับ unsafe head
- ไม่มี reorg เพิ่มเติม

### Step 5: Switch Back to Span Batch Mode (Optional)

เมื่อระบบกลับมาเสถียรแล้ว:

```bash
# เปลี่ยนกลับเป็น span batch mode เพื่อลด overhead
export OP_BATCHER_BATCH_TYPE=1

# Restart op-batcher
```

### Step 6: Re-enable User Transactions

```bash
# เปิดรับ transactions จาก users อีกครั้ง
# แจ้ง users ให้ resubmit transactions ที่หายไป
```

---

## Batch Type Comparison

| Feature | Singular Batch (type=0) | Span Batch (type=1) |
|---------|------------------------|---------------------|
| **Blocks per Batch** | 1 block | หลาย blocks ติดต่อกัน |
| **Overhead** | สูงกว่า | ต่ำกว่า (efficient) |
| **Recovery** | ✅ เหมาะสำหรับ recovery | ❌ เสี่ยงถูก drop ทั้ง batch |
| **Use Case** | Emergency recovery | Normal operation |
| **Introduced** | Default เดิม | Delta network upgrade |

---

## Best Practices

### 1. Monitoring & Alerting
```bash
# ตั้ง alert สำหรับ:
# - Batch submission delays
# - Sequencer downtime
# - Safe head stalling
# - Drift approaching limits
```

### 2. Batch Submission Frequency
```bash
# แนะนำตั้งค่า MAX_CHANNEL_DURATION
export OP_BATCHER_MAX_CHANNEL_DURATION=1500  # 5 hours in L1 blocks

# SUB_SAFETY_MARGIN
export OP_BATCHER_SUB_SAFETY_MARGIN=10  # 10 L1 blocks buffer
```

**คำเตือน:**
- ไม่แนะนำให้ตั้งค่าสูงกว่า 5 ชั่วโมง (1,800 L1 blocks)
- ต้องเหลือ buffer เพียงพอก่อนถึง 12 ชั่วโมง

### 3. Infrastructure Redundancy
- ใช้ multiple L1 RPC endpoints
- มี backup sequencer พร้อม failover
- Monitor L1 connectivity อย่างต่อเนื่อง

### 4. Documentation & Runbook
- เตรียม runbook สำหรับทีม operations
- ทำ disaster recovery drills เป็นประจำ
- มี communication plan สำหรับ users

---

## แนวทางอัตโนมัติในอนาคต (Proposed)

ทีม Optimism กำลังพัฒนาระบบอัตโนมัติ (อยู่ใน proposal):

### Incident Mode
1. **Auto-detect**: op-node ตรวจจับ sequence window expiration อัตโนมัติ
2. **Auto-switch**: Sequencer สร้างแต่ empty blocks อัตโนมัติเมื่ออยู่ใน incident mode
3. **Auto-recovery**: op-batcher ตรวจสอบ incident mode ผ่าน `optimism_syncStatus` RPC และเปลี่ยนเป็น singular batch mode อัตโนมัติ
4. **Auto-restore**: กลับสู่ span batch mode เมื่อ recovery เสร็จสิ้น

### RPC Enhancement
```json
{
  "jsonrpc": "2.0",
  "method": "optimism_syncStatus",
  "result": {
    "incident_mode": true,  // ← field ใหม่
    "safe_l2": { ... },
    "unsafe_l2": { ... }
  }
}
```

**สถานะ:** ยังไม่ได้ implement เพราะ:
- เป็นสถานการณ์ที่เกิดได้ยากมาก
- Sensitive ต่อการเปลี่ยนแปลง core components
- ต้องการการทดสอบอย่างละเอียด

---

## สรุป

### ระยะเวลาที่ Sequencer สามารถหยุดได้:
- ✅ **0-30 นาที**: Recovery อัตโนมัติได้
- ⚠️ **30 นาที - 12 ชั่วโมง**: Recovery ได้แต่อาจมี reorg
- ❌ **เกิน 12 ชั่วโมง**: ต้อง manual intervention

### การป้องกัน:
1. ตั้งค่า batch submission frequency ที่เหมาะสม (≤5 ชั่วโมง)
2. Monitor sequencer health และ batch submission
3. มี infrastructure redundancy
4. เตรียม runbook และทีมพร้อม on-call

### ข้อจำกัดของ Centralized Sequencer:
- Single point of failure
- ต้องการ manual intervention ในกรณีฉุกเฉิน
- User transactions อาจหายในกรณี downtime นาน

**หมายเหตุ:** นี่คือเหตุผลที่ Optimism กำลังพัฒนาไปสู่ Decentralized Sequencer ในอนาคต