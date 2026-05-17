# Qwen Telegram Sandbox

Docker-based sandbox environment for Qwen Code with network debugging tools.

## Features

### Network Testing Tools (เครื่องมือตรวจสอบเครือข่าย)
- **whois** - ตรวจสอบข้อมูลโดเมน (Domain information lookup)
- **wget** - ดาวน์โหลดไฟล์จากเว็บ (Download files from web)
- **curl** - ร้องขอ HTTP(S) และถ่ายโอนข้อมูล (HTTP(S) requests and transfers)
- **net-tools** - เครื่องมือเครือข่ายพื้นฐาน (ifconfig, netstat, etc.)
- **iputils-ping** - คำสั่ง ping เพื่อทดสอบการเชื่อมต่อ (ICMP ping utility)
- **iproute2** - เครื่องมือเครือข่ายสมัยใหม่ (ip command)
- **snmp** - โพรโทคอลสำหรับตรวจสอบและจัดการเครือข่าย (Network monitoring protocol)
- **nmap** - การสแกนเครือข่ายและตรวจสอบความปลอดภัย (Network scanning and security auditing)
- **mtr-tiny** - ผสม traceroute + ping (Traceroute + ping combined)
- **netcat-openbsd** - เครื่องมือปรับแต่ง network (Network debugging with nc)
- **tcpdump** - การจับแพ็กเก็ตเครือข่าย (Packet capture and analysis)
- **socat** - รีเลย์พอร์ตเครือข่าย (Network socket relay)

### System Utilities (เครื่องมือระบบ)
- **htop** - แสดง Process แบบ Real-time (Interactive process viewer)
- **screen**, **tmux** - Terminal multiplexers (จัดการหลายหน้าต่าง terminal)
- **tree** - แสดงโครงสร้างไดเรกทอรีแบบต้นไม้ (Directory structure visualization)
- **ffmpeg** - ประมวลผลมีเดีย (Multimedia processing)
- **jq** - ประมวลผล JSON (JSON processor)
- **bc** - คำนวณทางคณิตศาสตร์ (Calculator for arithmetic)
- **bash-completion** - การเติมคำอัตโนมัติใน bash (Shell auto-completion)

### Development Tools (เครื่องมือพัฒนา)
- **git**, **gh** - Git และ GitHub CLI
- **python3**, **python3-pip** - ระบบทองควิจ Python
- **unzip**, **rsync**, **ripgrep** - การจัดการไฟล์และค้นหา
- **lsof**, **procps**, **psmisc** - เครื่องมือจัดการ Process

## Quick Start (เริ่มต้นใช้งานอย่างรวดเร็ว)

### ขั้นตอนที่ 1: ตั้งค่า Environment Variables
คัดลอกไฟล์ `.env.example` ไปเป็น `.env` แล้วแก้ไขค่าตามความต้องการ:
```bash
cp .env.example .env
nano .env  # หรือใช้ editor ที่คุณชอบ
```

### ขั้นตอนที่ 2: Build Image (สร้าง Image)
```bash
docker build -t qwen-telegram .
```

### ขั้นตอนที่ 3: Run with Docker Compose
```bash
docker-compose up -d
```

### ขั้นตอนที่ 4: View Logs (ดู Log)
```bash
docker-compose logs -f
```

### ขั้นตอนที่ 5: Stop Container (หยุด Container)
```bash
docker-compose down
```

## Environment Variables (ตัวแปร Environment)

| ตัวแปร | คำอธิบาย | ค่าเริ่มต้น |
|--------|----------|-------------|
| `SANDBOX_NAME` | ชื่อ Container ของ Sandbox | `qwen-code-sandbox` |
| `OPENAI_BASE_URL` | API endpoint สำหรับ AI model | `https://ollama-pay.thaigqsoft.com/api/v1` |
| `OPENAI_API_KEY` | API key สำหรับ authentication | *ต้องกำหนดเอง* |
| `OPENAI_MODEL` | ชื่อ Model ที่ต้องการใช้ | `thaigqsoft_bot/preewar-coder:latest` |
| `TZ` | เขตาเวลา | `Asia/Bangkok` |

## Volumes (การ mounts ส่วนต่างๆ)

Container  mounts:
| ไดเรกทอรี | คำอธิบาย |
|-----------|----------|
| `/var/run/docker.sock` | Docker socket สำหรับ Docker-in-Docker |
| `/root/.qwen` | การตั้งค่าของ Qwen Code |
| `/root/cmd` | ไดเรกทอรีสำหรับทำงาน |
| `/root/.ssh` | SSH keys สำหรับการเชื่อมต่อ |
| `/root/.config` | ไฟล์การตั้งค่าทั่วไป |
| `/root/.aws` | AWS credentials สำหรับเชื่อมต่อกับ AWS |
| `/workspace/` | พื้นที่ทำงานของคุณ |
| `/Volumes/DATA_SSD_1TB/` | ไดเรกทอรีข้อมูลภายนอก (ปรับได้ตามจริง) |
| `./` (current directory) | ไดเรกทอรีของโปรเจกต์นี้ |



### Container ไม่สามารถ start ได้
```bash
docker-compose rm -f qwen-code
docker-compose up -d
```

### รีเซ็ตการตั้งค่าทั้งหมด
```bash
docker-compose down
rm -rf /root/.qwen
docker-compose up -d
```

### ตรวจสอบ Logs
```bash
docker-compose logs qwen-code
docker-compose logs -f qwen-code
```

## Security Notes (หมายเหตุด้านความปลอดภัย)

⚠️ **สำคัญ**: 
- อย่า commit ไฟล์ `.env` หรือคีย์ API ใดๆ ใน Git
- ใช้ `.gitignore` เพื่อป้องกันไฟล์ sensitive หลุดออก public
- เปลี่ยน API key ทันทีถ้าคุณสงสัยว่ามีการรั่วไหล

## License

MIT License
