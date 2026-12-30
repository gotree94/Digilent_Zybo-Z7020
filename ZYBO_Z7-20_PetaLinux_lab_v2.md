# ZYBO Z7-20 PetaLinux 실습: 리눅스에서 PL 예제 제어하기

Vitis 실습에서 만든 `system_wrapper.xsa`를 그대로 사용해 리눅스를 부팅하고, **셸(`devmem`)**과 **UIO C 프로그램**으로 예제 1~7을 제어합니다.

> **버전 안내:** PetaLinux는 지원 종료 단계이며, AMD는 신규 프로젝트에 Yocto 기반 **EDF**(Embedded Development Framework)를 권장합니다. 이 문서는 앞의 Vivado 2022.2 XSA에 맞춰 **PetaLinux 2022.2**를 사용합니다. 도구와 XSA의 버전은 맞춰 주세요.

## 1. 준비물

| 항목 | 내용 |
|---|---|
| 호스트 PC | **Ubuntu 20.04 LTS** 64비트 (20.04.6 VirtualBox에서 설치 진행 확인) |
| 가상머신 권장 사양 | 디스크 150 GB 이상, RAM 16 GB 권장 |
| 설치 파일 | `petalinux-v2022.2-10141622-installer.run` |
| 입력 파일 | Vivado **2022.2**의 `system_wrapper.xsa` (비트스트림 포함) |
| 보드 | ZYBO Z7-20, microSD 카드, USB 케이블 |

Vivado, XSA, PetaLinux의 버전은 모두 **2022.2**로 맞춥니다. 22.04는 2022.2 실습에 권장하지 않습니다.

## 2. PetaLinux 설치

`root`가 아닌 일반 계정에서 실행합니다.

### 2.1 필수 패키지

```bash
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install -y build-essential gcc g++ make net-tools xterm autoconf libtool texinfo \
    zlib1g-dev zlib1g:i386 gcc-multilib libncurses5 libncurses5-dev libncursesw5-dev libtinfo5 \
    libssl-dev flex bison chrpath socat diffstat gawk rsync bc cpio \
    python3 git unzip wget

sudo dpkg-reconfigure dash          # "No" 선택 (bash 사용)
```

- `build-essential`이 없으면 설치 프로그램이 중단됩니다.
- `libtinfo5`가 없으면 설치는 되지만 3절의 XSA 가져오기가 실패합니다.

### 2.2 설치

```bash
mkdir -p ~/petalinux/2022.2
chmod +x petalinux-v2022.2-10141622-installer.run
./petalinux-v2022.2-10141622-installer.run -d ~/petalinux/2022.2 -p arm
```

파일 이름의 버전을 확인합니다. 다른 버전이 설치된 폴더에는 덮어 설치하지 않습니다.

### 2.3 환경 설정과 버전 확인

터미널을 새로 열 때마다 실행합니다.

```bash
source ~/petalinux/2022.2/settings.sh
echo $PETALINUX_VER          # 2022.2
```

| 메시지 | 의미 |
|---|---|
| `WARNING: This is not a supported OS` | 20.04.6에서 표시될 수 있음. 이후 오류가 없으면 진행 |
| `WARNING: No tftp server found` | 네트워크 부팅용. SD 부팅에서는 무시 |

## 3. 프로젝트 생성

### 3.1 XSA 복사

윈도우에서 만든 XSA를 리눅스의 `~/xsa/`에 복사합니다(USB, 공유 폴더, `scp` 등).

```bash
mkdir -p ~/xsa ~/work
```

```powershell
# 윈도우 PowerShell에서 scp를 쓰는 경우 (리눅스에 SSH 서버 필요)
scp C:\work\zybo\system_wrapper.xsa 사용자명@리눅스IP:~/xsa/
```

### 3.2 생성과 XSA 가져오기

프로젝트는 **설치 폴더 밖**, 리눅스 자체 디스크에 만듭니다.

```bash
cd ~/work
petalinux-create -t project --template zynq -n zybo_linux
cd zybo_linux
petalinux-config --get-hw-description=$HOME/xsa/system_wrapper.xsa
```

설정 메뉴(파란 화면)가 나타나면 아래를 확인하고 **Save → Exit** 합니다.

- **Subsystem AUTO Hardware Settings → Serial Settings**: `ps7_uart_1`, 115200
- **Image Packaging Configuration → Root filesystem type**: `INITRD`

### 3.3 `Kconfig.syshw` 오류가 날 때

```text
ERROR: Failed to generate .../build/misc/config/Kconfig.syshw
ERROR: Failed to Kconfig project
```

화면의 메시지만으로는 원인을 알 수 없으므로 로그를 확인합니다.

```bash
grep -n -i -E "error|not found|cannot|fail" build/config.log | tail -n 30
```

로그에 `libtinfo.so.5: cannot open shared object file`이 있으면 다음과 같이 해결합니다. 프로젝트 재생성이나 재설치는 필요 없습니다.

```bash
sudo apt install -y libtinfo5 libncurses5
petalinux-config --get-hw-description=$HOME/xsa/system_wrapper.xsa
```

### 3.4 하드웨어를 수정한 경우

Vivado에서 Top이 `system_wrapper`인지 확인하고 XSA를 다시 내보냅니다(*Include bitstream*). `~/xsa/`에 덮어쓴 뒤 3.2의 `petalinux-config` 명령을 다시 실행하고 빌드합니다.

## 4. 디바이스 트리: PL 모듈을 UIO로 등록

먼저 생성된 노드의 이름을 확인합니다.

```bash
petalinux-build -c device-tree
grep -n -A6 "zybo_axi_examples" components/plnx_workspace/device-tree/device-tree/pl.dtsi
```

`project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi`를 다음과 같이 수정합니다.

```dts
/include/ "system-conf.dtsi"
/ {
    chosen {
        bootargs = "console=ttyPS0,115200 earlycon root=/dev/ram0 rw uio_pdrv_genirq.of_id=generic-uio";
    };
};

&zybo_axi_examples_0 {
    compatible = "generic-uio";
};
```

`&` 뒤의 이름은 `pl.dtsi`의 레이블과 같아야 합니다.

## 5. 커널 설정

```bash
petalinux-config -c kernel
```

**Device Drivers → Userspace I/O drivers**에서 아래 두 항목을 `<*>`로 설정합니다.

- `Userspace I/O platform driver with generic irq handling`
- 상위 항목 `Userspace I/O drivers`

## 6. 애플리케이션 `exctl` 작성

```bash
petalinux-create -t apps --template c --name exctl --enable
```

`project-spec/meta-user/recipes-apps/exctl/files/exctl.c`를 아래 코드로 바꿉니다.

```c
/* exctl.c : ZYBO PL 예제 제어 (UIO) */
#define _DEFAULT_SOURCE
#include <fcntl.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>

#define EX_PHYS   0x43C00000UL
#define MAP_LEN   0x1000

enum { REG_CTRL, REG_VSW, REG_VBTN, REG_STAT };   /* 32비트 인덱스 */
#define CTRL_VSW  (1U << 8)
#define CTRL_VBTN (1U << 9)

static volatile uint32_t *reg;
static int errors;

/* 물리 주소가 일치하는 /dev/uioN을 찾아 mmap */
static int open_uio(void)
{
    char path[64];
    unsigned long addr;
    int i, fd, ok;
    FILE *fp;
    void *p;

    for (i = 0; i < 16; i++) {
        snprintf(path, sizeof path, "/sys/class/uio/uio%d/maps/map0/addr", i);
        fp = fopen(path, "r");
        if (!fp) continue;
        ok = (fscanf(fp, "%lx", &addr) == 1 && addr == EX_PHYS);
        fclose(fp);
        if (!ok) continue;

        snprintf(path, sizeof path, "/dev/uio%d", i);
        fd = open(path, O_RDWR | O_SYNC);
        if (fd < 0) { perror(path); return -1; }
        p = mmap(NULL, MAP_LEN, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
        close(fd);
        if (p == MAP_FAILED) { perror("mmap"); return -1; }
        reg = p;
        return 0;
    }
    fprintf(stderr, "UIO device for 0x%lx not found\n", EX_PHYS);
    return -1;
}

static uint32_t get_led(void) { return (reg[REG_STAT] >> 8) & 0xF; }
static void set_sw(uint32_t v) { reg[REG_VSW] = v; usleep(10); }

static void select_ex(int n)
{
    reg[REG_VBTN] = 0;
    reg[REG_VSW]  = 0;
    reg[REG_CTRL] = CTRL_VSW | CTRL_VBTN | n;
    usleep(10);
}

static void press(int n)
{
    reg[REG_VBTN] = 1U << n;  usleep(20000);
    reg[REG_VBTN] = 0;        usleep(20000);
}

static void status(void)
{
    uint32_t s = reg[REG_STAT];
    printf("ex%u SW=%X BTN=%X LED=%X RGB=%X\n",
           (unsigned)(reg[REG_CTRL] & 7), (unsigned)(s & 0xF),
           (unsigned)((s >> 4) & 0xF), (unsigned)((s >> 8) & 0xF),
           (unsigned)((s >> 12) & 7));
}

static void check(const char *name, uint32_t got, uint32_t exp)
{
    if (got != exp) {
        errors++;
        printf("  FAIL %s: got %u, expected %u\n", name, (unsigned)got, (unsigned)exp);
    }
}

static void self_test(void)
{
    uint32_t v, a, b, g;
    int i;

    puts("ex1~ex3 combinational");
    select_ex(1);
    for (v = 0; v < 16; v++) { set_sw(v); check("ex1", get_led(), v); }

    select_ex(2);
    for (v = 0; v < 16; v++) {
        a = v & 1;  b = (v >> 1) & 1;
        g = (a & b) | ((a | b) << 1) | ((a ^ b) << 2) | ((a ^ 1) << 3);
        set_sw(v);  check("ex2", get_led(), g);
    }

    select_ex(3);
    for (v = 0; v < 16; v++) {
        a = v & 3;  b = v >> 2;
        set_sw(v);
        reg[REG_VBTN] = 0;  usleep(10);  check("ex3 add", get_led(), (a + b) & 7);
        reg[REG_VBTN] = 1;  usleep(10);  check("ex3 sub", get_led(), (a - b) & 7);
    }

    puts("ex4 counter");
    select_ex(4);
    press(0);
    usleep(3500000);
    check("ex4", get_led(), 3);

    puts("ex5 button counter");
    select_ex(5);
    press(3);  check("ex5 reset", get_led(), 0);
    press(0);  press(0);  press(0);  check("ex5 up", get_led(), 3);
    press(1);  check("ex5 down", get_led(), 2);

    puts("ex6 running led");
    select_ex(6);
    reg[REG_VBTN] = 1;  usleep(1000);
    reg[REG_VBTN] = 0;  usleep(250000);
    for (i = 0; i < 4; i++) {
        check("ex6", get_led(), 1U << i);
        usleep(500000);
    }

    puts("ex7: observe LD6 (red + blue breathing, 5 s)");
    select_ex(7);
    set_sw(0xD);
    sleep(5);

    printf("=== %s (errors=%d) ===\n", errors ? "FAIL" : "PASS", errors);
}

static void usage(void)
{
    puts("usage: exctl test | status | select <1-7> | sw <0-15> | btn <0-3> | hw <1-7>");
}

int main(int argc, char **argv)
{
    long n = (argc > 2) ? strtol(argv[2], NULL, 0) : -1;

    if (argc < 2) { usage(); return 1; }
    if (open_uio()) return 1;

    if (!strcmp(argv[1], "test"))        { self_test(); return errors != 0; }
    else if (!strcmp(argv[1], "status")) { }
    else if (!strcmp(argv[1], "select") && n >= 1 && n <= 7) select_ex((int)n);
    else if (!strcmp(argv[1], "hw") && n >= 1 && n <= 7)     reg[REG_CTRL] = (uint32_t)n;
    else if (!strcmp(argv[1], "sw") && n >= 0 && n <= 15)    set_sw((uint32_t)n);
    else if (!strcmp(argv[1], "btn") && n >= 0 && n <= 3)    press((int)n);
    else { usage(); return 1; }

    usleep(10);
    status();
    return 0;
}
```

## 7. 빌드와 SD 카드 부팅

```bash
petalinux-build
petalinux-package --boot --fsbl images/linux/zynq_fsbl.elf \
    --fpga images/linux/system.bit --u-boot --force
```

1. FAT32로 포맷한 microSD의 루트에 `images/linux/`의 `BOOT.BIN`, `image.ub`, `boot.scr`를 복사합니다.
2. JP5를 **SD**에 둡니다.
3. 시리얼 터미널(115200 8N1)을 열고 전원을 켭니다.
4. 사용자 `petalinux`로 로그인하고, 첫 로그인 때 비밀번호를 설정합니다.

## 8. 보드에서 확인

### 8.1 UIO 등록 확인

```bash
ls /dev/uio*
cat /sys/class/uio/uio*/maps/map0/addr      # 0x43c00000이 있어야 함
```

### 8.2 `devmem`으로 레지스터 접근

```bash
sudo devmem 0x43C00000 32 0x301   # ex1, 가상 SW/BTN
sudo devmem 0x43C00004 32 0xA     # LD1, LD3 점등
sudo devmem 0x43C0000C            # 상태 읽기: 0x00000A0A
```

### 8.3 `exctl` 사용

```bash
sudo exctl test          # 자동 시험
sudo exctl select 5      # 버튼 카운터 선택
sudo exctl btn 0         # +1
sudo exctl hw 6          # 보드의 실제 SW/BTN으로 조작
sudo exctl status
```

### 8.4 셸 스크립트 (`count.sh`)

```bash
#!/bin/sh
# 예제 1을 이용해 LED에 0~15 표시
devmem 0x43C00000 32 0x301
i=0
while [ $i -le 15 ]; do
    devmem 0x43C00004 32 $i
    sleep 0.3 2>/dev/null || sleep 1
    i=$((i + 1))
done
```

```bash
sudo sh count.sh
```

## 9. 문제 해결

| 증상 | 확인할 것 |
|---|---|
| `Kconfig.syshw` 생성 실패, `libtinfo.so.5` 오류 | `sudo apt install libtinfo5` |
| `/dev/uio*` 없음 | `cat /proc/cmdline`에 `of_id=generic-uio`가 있는지, 커널 UIO 설정 |
| 레지스터 접근 시 보드가 멈춤 | `BOOT.BIN`에 비트스트림 포함 여부, Base Address, `FCLK_CLK0` |
| 빌드에서 `&zybo_axi_examples_0` 오류 | `pl.dtsi`의 실제 레이블 이름 |
| 시간 관련 시험만 가끔 FAIL | 리눅스 스케줄링 지연 가능성, 다른 작업을 종료하고 재실행 |

## 10. 실습 과제

1. `exctl`에 `watch` 명령을 추가해 상태가 바뀔 때만 출력해 보세요.
2. `/dev/mem` 방식과 UIO 방식의 차이(권한, 접근 범위)를 비교해 보세요.
3. PL에 인터럽트 출력을 추가하고 `/dev/uioN`의 `read()`로 버튼 이벤트를 기다려 보세요.
4. 같은 하드웨어를 AXI GPIO로 바꿔 리눅스 GPIO 드라이버(`libgpiod`)로 제어해 보세요.
