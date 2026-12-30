# ZYBO Z7-20 Zynq 실습: PL 예제를 PS에 연결하고 Vitis로 확인하기

앞의 PL 예제 7개를 **수정 없이** AXI4-Lite 모듈 하나에 담고, ARM(PS)에서 가상 스위치·버튼을 넣어 결과를 UART로 확인합니다.

- 기준 버전: Vivado / Vitis 2022.2 (Classic)
- 디바이스: `xc7z020clg400-1`
- 필요 파일: `debounce.v`, `ex1_sw_led.v` ~ `ex7_rgb_pwm.v`

## 1. 구조

```mermaid
flowchart LR
    PS["Zynq PS<br/>Cortex-A9"] -- M_AXI_GP0 --> IC["AXI Interconnect"]
    IC --> EX["zybo_axi_examples<br/>레지스터 + ex1~ex7"]
    PS -- FCLK_CLK0 125 MHz --> EX
    SW["보드 SW / BTN"] --> EX
    EX --> LED["LD0~3 / LD6"]
    PS -- UART1 --> PC["PC 터미널"]
```

PL 클럭을 `FCLK_CLK0` 125 MHz로 맞추면 예제의 시간 파라미터를 그대로 쓸 수 있습니다.

## 2. 레지스터 맵 (Base `0x43C00000`)

| Offset | 이름 | R/W | 비트 |
|---|---|---|---|
| `0x00` | CTRL | R/W | `[2:0]` 예제 번호(1~7), `[8]` SW를 소프트웨어 값으로, `[9]` BTN을 소프트웨어 값으로 |
| `0x04` | VSW | R/W | `[3:0]` 가상 스위치 |
| `0x08` | VBTN | R/W | `[3:0]` 가상 버튼 |
| `0x0C` | STATUS | R | `[3:0]` 적용 중인 SW, `[7:4]` BTN, `[11:8]` LED, `[14:12]` R,G,B |

`CTRL[9:8] = 0`이면 Vitis에서 예제만 고르고, 조작은 보드의 실제 스위치와 버튼으로 합니다.

## 3. RTL: `zybo_axi_examples.v`

선택되지 않은 예제에는 입력을 `0`으로 넣어, 버튼 조작이 다른 예제의 상태를 바꾸지 않게 합니다.

```verilog
// zybo_axi_examples.v
module zybo_axi_examples (
    input  wire        s_axi_aclk,
    input  wire        s_axi_aresetn,
    input  wire [3:0]  s_axi_awaddr,
    input  wire        s_axi_awvalid,
    output wire        s_axi_awready,
    input  wire [31:0] s_axi_wdata,
    input  wire [3:0]  s_axi_wstrb,
    input  wire        s_axi_wvalid,
    output wire        s_axi_wready,
    output wire [1:0]  s_axi_bresp,
    output reg         s_axi_bvalid,
    input  wire        s_axi_bready,
    input  wire [3:0]  s_axi_araddr,
    input  wire        s_axi_arvalid,
    output wire        s_axi_arready,
    output reg  [31:0] s_axi_rdata,
    output wire [1:0]  s_axi_rresp,
    output reg         s_axi_rvalid,
    input  wire        s_axi_rready,

    input  wire [3:0]  sw,
    input  wire [3:0]  btn,
    output wire [3:0]  led,
    output wire        led6_r, led6_g, led6_b
);
    reg [9:0] ctrl = 10'd1;
    reg [3:0] vsw  = 4'd0;
    reg [3:0] vbtn = 4'd0;

    // ---------- AXI4-Lite write ----------
    wire wr = s_axi_awvalid & s_axi_wvalid & ~s_axi_bvalid;
    assign s_axi_awready = wr;
    assign s_axi_wready  = wr;
    assign s_axi_bresp   = 2'b00;

    always @(posedge s_axi_aclk) begin
        if (!s_axi_aresetn) begin
            ctrl <= 10'd1;
            vsw  <= 4'd0;
            vbtn <= 4'd0;
            s_axi_bvalid <= 1'b0;
        end else begin
            if (wr) begin
                s_axi_bvalid <= 1'b1;
                case (s_axi_awaddr[3:2])
                    2'd0: begin
                        if (s_axi_wstrb[0]) ctrl[7:0] <= s_axi_wdata[7:0];
                        if (s_axi_wstrb[1]) ctrl[9:8] <= s_axi_wdata[9:8];
                    end
                    2'd1: if (s_axi_wstrb[0]) vsw  <= s_axi_wdata[3:0];
                    2'd2: if (s_axi_wstrb[0]) vbtn <= s_axi_wdata[3:0];
                    default: ;
                endcase
            end else if (s_axi_bready) begin
                s_axi_bvalid <= 1'b0;
            end
        end
    end

    // ---------- 입력 선택 ----------
    reg [3:0] sw_s0 = 4'd0, sw_s1 = 4'd0, btn_s0 = 4'd0, btn_s1 = 4'd0;
    always @(posedge s_axi_aclk) begin
        sw_s0  <= sw;   sw_s1  <= sw_s0;
        btn_s0 <= btn;  btn_s1 <= btn_s0;
    end

    wire [3:0] in_sw  = ctrl[8] ? vsw  : sw_s1;
    wire [3:0] in_btn = ctrl[9] ? vbtn : btn_s1;

    // ---------- 예제 인스턴스 ----------
    wire [3:0] ex_led [1:7];
    wire [2:0] ex_rgb [1:7];
    wire [3:0] g_sw   [1:7];
    wire [3:0] g_btn  [1:7];

    genvar i;
    generate
        for (i = 1; i <= 7; i = i + 1) begin : gate
            assign g_sw[i]  = (ctrl[2:0] == i) ? in_sw  : 4'd0;
            assign g_btn[i] = (ctrl[2:0] == i) ? in_btn : 4'd0;
        end
    endgenerate

`define EX_PORTS(n) .clk(s_axi_aclk), .sw(g_sw[n]), .btn(g_btn[n]), .led(ex_led[n]), \
    .led6_r(ex_rgb[n][2]), .led6_g(ex_rgb[n][1]), .led6_b(ex_rgb[n][0])

    ex1_sw_led      u1 (`EX_PORTS(1));
    ex2_gates       u2 (`EX_PORTS(2));
    ex3_addsub      u3 (`EX_PORTS(3));
    ex4_counter     u4 (`EX_PORTS(4));
    ex5_btn_counter u5 (`EX_PORTS(5));
    ex6_running_led u6 (`EX_PORTS(6));
    ex7_rgb_pwm     u7 (`EX_PORTS(7));

    wire       valid = (ctrl[2:0] != 3'd0);
    assign led                      = valid ? ex_led[ctrl[2:0]] : 4'd0;
    assign {led6_r, led6_g, led6_b} = valid ? ex_rgb[ctrl[2:0]] : 3'd0;

    // ---------- AXI4-Lite read ----------
    assign s_axi_arready = s_axi_arvalid & ~s_axi_rvalid;
    assign s_axi_rresp   = 2'b00;

    always @(posedge s_axi_aclk) begin
        if (!s_axi_aresetn) begin
            s_axi_rvalid <= 1'b0;
            s_axi_rdata  <= 32'd0;
        end else if (s_axi_arready) begin
            s_axi_rvalid <= 1'b1;
            case (s_axi_araddr[3:2])
                2'd0: s_axi_rdata <= {22'd0, ctrl};
                2'd1: s_axi_rdata <= {28'd0, vsw};
                2'd2: s_axi_rdata <= {28'd0, vbtn};
                2'd3: s_axi_rdata <= {17'd0, led6_r, led6_g, led6_b, led, in_btn, in_sw};
            endcase
        end else if (s_axi_rready) begin
            s_axi_rvalid <= 1'b0;
        end
    end
endmodule
```

## 4. XDC: `zybo_z7_20_zynq.xdc`

PL 전용 XDC에서 **`clk` 두 줄을 뺀** 파일입니다. 클럭은 PS가 공급하므로 기존 XDC는 프로젝트에 넣지 않습니다.

```tcl
set_property -dict { PACKAGE_PIN G15 IOSTANDARD LVCMOS33 } [get_ports { sw[0] }]
set_property -dict { PACKAGE_PIN P15 IOSTANDARD LVCMOS33 } [get_ports { sw[1] }]
set_property -dict { PACKAGE_PIN W13 IOSTANDARD LVCMOS33 } [get_ports { sw[2] }]
set_property -dict { PACKAGE_PIN T16 IOSTANDARD LVCMOS33 } [get_ports { sw[3] }]

set_property -dict { PACKAGE_PIN K18 IOSTANDARD LVCMOS33 } [get_ports { btn[0] }]
set_property -dict { PACKAGE_PIN P16 IOSTANDARD LVCMOS33 } [get_ports { btn[1] }]
set_property -dict { PACKAGE_PIN K19 IOSTANDARD LVCMOS33 } [get_ports { btn[2] }]
set_property -dict { PACKAGE_PIN Y16 IOSTANDARD LVCMOS33 } [get_ports { btn[3] }]

set_property -dict { PACKAGE_PIN M14 IOSTANDARD LVCMOS33 } [get_ports { led[0] }]
set_property -dict { PACKAGE_PIN M15 IOSTANDARD LVCMOS33 } [get_ports { led[1] }]
set_property -dict { PACKAGE_PIN G14 IOSTANDARD LVCMOS33 } [get_ports { led[2] }]
set_property -dict { PACKAGE_PIN D18 IOSTANDARD LVCMOS33 } [get_ports { led[3] }]

set_property -dict { PACKAGE_PIN V16 IOSTANDARD LVCMOS33 } [get_ports { led6_r }]
set_property -dict { PACKAGE_PIN F17 IOSTANDARD LVCMOS33 } [get_ports { led6_g }]
set_property -dict { PACKAGE_PIN M17 IOSTANDARD LVCMOS33 } [get_ports { led6_b }]
```

## 5. Vivado 블록 디자인

1. **Create Project**의 **Boards** 탭에서 `Zybo Z7-20`을 선택합니다. 목록에 없으면 새로고침 후 내려받습니다. DDR 설정이 보드 파일에 들어 있으므로 Part만 선택하지 않습니다.
2. Verilog 파일 9개(`debounce.v`, `ex1`~`ex7`, `zybo_axi_examples.v`)와 XDC를 추가합니다.
3. **Create Block Design**(`system`) 후 **ZYNQ7 Processing System**을 추가합니다.
4. **Run Block Automation**에서 *Apply Board Preset*을 켠 상태로 실행합니다.
5. PS 블록을 더블클릭해 **Clock Configuration → PL Fabric Clocks → FCLK_CLK0 = 125 MHz**로 설정합니다. **UART1(MIO 48..49)**이 켜져 있는지도 확인합니다.
6. 캔버스 우클릭 → **Add Module** → `zybo_axi_examples`를 추가합니다.
7. **Run Connection Automation**으로 `s_axi`를 `M_AXI_GP0`에 연결합니다.
8. `sw`, `btn`, `led`, `led6_r`, `led6_g`, `led6_b` 핀을 선택해 **Make External**(Ctrl+T)을 실행하고, 생성된 포트 이름에서 **`_0`을 지웁니다**.
9. **Address Editor**에서 Base Address를 `0x43C0_0000`으로 설정합니다.
10. **Validate Design** → Sources에서 `system.bd` 우클릭 → **Create HDL Wrapper**. 이어서 **`system_wrapper`를 우클릭해 Set as Top**으로 지정한 뒤 **Generate Bitstream**을 실행합니다. `zybo_axi_examples`가 Top이면 AXI 신호가 FPGA 핀으로 잡혀 `[Place 30-58]` 오류가 납니다.
11. **File → Export → Export Hardware** → *Include bitstream* → `system_wrapper.xsa`.

## 6. Vitis 애플리케이션

1. Vitis에서 **Create Application Project**를 선택하고 XSA로 플랫폼을 만듭니다.
2. Processor `ps7_cortexa9_0`, OS `standalone`, 템플릿 **Hello World**를 선택합니다.
3. `helloworld.c` 내용을 아래 코드로 바꾸고 Build합니다.

> Vitis Unified(2023.2 이후)에서는 Platform Component와 Application Component를 따로 만듭니다. 소스 코드는 같습니다.

```c
/* main.c */
#include <stdint.h>
#include "xil_io.h"
#include "xil_printf.h"
#include "sleep.h"

#define EX_BASE   0x43C00000U      /* Vivado Address Editor 값과 일치 */
#define REG_CTRL  (EX_BASE + 0x00)
#define REG_VSW   (EX_BASE + 0x04)
#define REG_VBTN  (EX_BASE + 0x08)
#define REG_STAT  (EX_BASE + 0x0C)

#define CTRL_VSW  (1U << 8)
#define CTRL_VBTN (1U << 9)

static int errors;

static void set_sw(uint32_t v)  { Xil_Out32(REG_VSW, v); usleep(1); }
static void set_btn(uint32_t v) { Xil_Out32(REG_VBTN, v); }
static uint32_t get_led(void)   { return (Xil_In32(REG_STAT) >> 8) & 0xF; }

static void select_ex(int n)
{
    set_btn(0);
    set_sw(0);
    Xil_Out32(REG_CTRL, CTRL_VSW | CTRL_VBTN | n);
    usleep(1);
}

static void press(int n)           /* 디바운스(10 ms)보다 길게 누름 */
{
    set_btn(1U << n);  usleep(20000);
    set_btn(0);        usleep(20000);
}

static void check(const char *name, uint32_t got, uint32_t exp)
{
    if (got != exp) {
        errors++;
        xil_printf("  FAIL %s: got %d, expected %d\r\n", name, (int)got, (int)exp);
    }
}

static void test_comb(void)        /* 예제 1~3: 모든 스위치 조합 */
{
    uint32_t v, a, b, g;

    xil_printf("ex1 sw->led\r\n");
    select_ex(1);
    for (v = 0; v < 16; v++) { set_sw(v); check("ex1", get_led(), v); }

    xil_printf("ex2 gates\r\n");
    select_ex(2);
    for (v = 0; v < 16; v++) {
        a = v & 1;  b = (v >> 1) & 1;
        g = (a & b) | ((a | b) << 1) | ((a ^ b) << 2) | ((a ^ 1) << 3);
        set_sw(v);  check("ex2", get_led(), g);
    }

    xil_printf("ex3 add/sub\r\n");
    select_ex(3);
    for (v = 0; v < 16; v++) {
        a = v & 3;  b = v >> 2;
        set_sw(v);
        set_btn(0);  usleep(1);  check("ex3 add", get_led(), (a + b) & 7);
        set_btn(1);  usleep(1);  check("ex3 sub", get_led(), (a - b) & 7);
    }
}

static void test_counter(void)     /* 예제 4 */
{
    xil_printf("ex4 1s counter (about 4 s)\r\n");
    select_ex(4);
    press(0);                      /* reset */
    usleep(3500000);
    check("ex4", get_led(), 3);
}

static void test_button(void)      /* 예제 5 */
{
    xil_printf("ex5 debounce counter\r\n");
    select_ex(5);
    press(3);             check("ex5 reset", get_led(), 0);
    press(0); press(0); press(0);
                          check("ex5 up", get_led(), 3);
    press(1);             check("ex5 down", get_led(), 2);
}

static void test_running(void)     /* 예제 6 */
{
    static const uint32_t left[4]  = {1, 2, 4, 8};
    static const uint32_t right[4] = {1, 8, 4, 2};
    int dir, i;

    xil_printf("ex6 running led (about 4 s)\r\n");
    select_ex(6);
    for (dir = 0; dir < 2; dir++) {
        set_sw(dir << 2);
        set_btn(1);  usleep(1000);
        set_btn(0);  usleep(250000);          /* 구간 중앙에서 읽기 */
        for (i = 0; i < 4; i++) {
            check("ex6", get_led(), dir ? right[i] : left[i]);
            usleep(500000);
        }
    }
}

static void test_pwm(void)         /* 예제 7: 듀티 측정 */
{
    const int N = 100000;
    int i, c, high[3] = {0, 0, 0};
    uint32_t rgb;

    xil_printf("ex7 rgb pwm\r\n");
    select_ex(7);
    set_sw(0x5);                   /* R, B ON / G OFF */
    for (i = 0; i < N; i++) {
        rgb = (Xil_In32(REG_STAT) >> 12) & 7;
        for (c = 0; c < 3; c++) high[c] += (rgb >> c) & 1;
    }
    xil_printf("  duty R=%d%% G=%d%% B=%d%% (expect about 12, 0, 12)\r\n",
               high[2] / (N / 100), high[1] / (N / 100), high[0] / (N / 100));
    check("ex7 R", high[2] > N / 10 && high[2] < N * 15 / 100, 1);
    check("ex7 G", high[1], 0);
    check("ex7 B", high[0] > N / 10 && high[0] < N * 15 / 100, 1);
}

static void manual_mode(void)      /* 보드의 실제 SW/BTN 사용 */
{
    uint32_t s, prev;
    int n;

    for (;;) {
        for (n = 1; n <= 7; n++) {
            xil_printf("\r\n[manual] ex%d (15 s)\r\n", n);
            Xil_Out32(REG_CTRL, n);
            prev = 0xFFFFFFFF;
            for (int t = 0; t < 150; t++) {
                s = Xil_In32(REG_STAT) & 0xFFF;
                if (s != prev) {
                    xil_printf("  SW=%x BTN=%x LED=%x\r\n",
                               (int)(s & 0xF), (int)((s >> 4) & 0xF), (int)(s >> 8));
                    prev = s;
                }
                usleep(100000);
            }
        }
    }
}

int main(void)
{
    xil_printf("\r\n=== ZYBO Z7-20 PL examples test ===\r\n");
    test_comb();
    test_counter();
    test_button();
    test_running();
    test_pwm();
    xil_printf("=== %s (errors=%d) ===\r\n", errors ? "FAIL" : "PASS", errors);
    manual_mode();
    return 0;
}
```

## 7. 실행과 확인

1. JP5를 **JTAG**에 두고 USB를 연결합니다.
2. 시리얼 터미널을 **115200 8N1**로 엽니다.
3. 애플리케이션 우클릭 → **Run As → Launch Hardware**. Run Configuration의 *Program FPGA*가 켜져 있는지 확인합니다.
4. 자동 시험 중에는 LED가 시험에 따라 바뀌고, 마지막에 `PASS` 또는 `FAIL`이 출력됩니다.
5. 이후 수동 모드에서 15초마다 예제가 바뀌며, 보드의 스위치와 버튼으로 조작합니다.

## 8. 문제 해결

| 증상 | 확인할 것 |
|---|---|
| `[Place 30-58]`, `s_axi_*` 핀 배치 실패 | Top 모듈이 `system_wrapper`인지 확인 |
| 첫 레지스터 접근에서 멈춤 | 비트스트림 다운로드 여부, Base Address |
| 터미널 출력 없음 | COM 포트, UART1 활성화, 115200 |
| 비트스트림 생성 시 I/O 오류 | 외부 포트 이름의 `_0`, XDC 이름 일치 |
| 시간 관련 시험만 FAIL | `FCLK_CLK0`가 125 MHz인지 |

## 9. 실습 과제

1. UART로 예제 번호를 입력받아 전환하는 메뉴를 만들어 보세요.
2. 같은 입출력을 **AXI GPIO** IP로 구성하고 코드를 비교해 보세요.
3. ILA를 추가해 AXI 쓰기 파형과 LED 변화를 관찰해 보세요.
