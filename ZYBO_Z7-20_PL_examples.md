# ZYBO Z7-20 PL(FPGA) 전용 Verilog 예제

PS(ARM)를 쓰지 않고 PL만으로 스위치, 버튼, LED를 다루는 예제 7개입니다.

## 1. 보드와 프로젝트 설정

| 항목 | 값 |
|---|---|
| 보드 | Digilent ZYBO Z7-20 |
| 디바이스 | `xc7z020clg400-1` |
| PL 클럭 | 125 MHz (`K17`) |
| 버튼 / 스위치 / LED | 누르거나 올리면 `1`, LED는 `1`이면 점등 |

> 구형 **ZYBO**(Z7이 아닌 초기 모델)는 핀 배치가 다르므로 아래 XDC를 그대로 쓰면 안 됩니다.

### Vivado 진행 순서

1. **Create Project → RTL Project**에서 Part를 `xc7z020clg400-1`로 선택합니다. 보드 파일이 설치되어 있으면 Boards에서 Zybo Z7-20을 골라도 됩니다.
2. 예제의 `.v` 파일을 Design Sources에, `zybo_z7_20.xdc`를 Constraints에 추가합니다.
3. 실행할 모듈을 우클릭해 **Set as Top**으로 지정합니다.
4. **Generate Bitstream**을 실행합니다.
5. 점퍼 **JP5를 JTAG**에 두고 USB(PROG/UART)를 연결한 뒤, **Hardware Manager → Open Target → Program Device**를 실행합니다.

PL 단독 설계에서는 `ZPS7-1` (PS7 block required) 경고가 나올 수 있으며, 이 예제에서는 무시해도 됩니다. JTAG로 올린 회로는 전원을 끄면 사라집니다.

## 2. 공통 XDC (`zybo_z7_20.xdc`)

모든 예제의 최상위 포트를 동일하게 맞췄으므로 XDC 파일 하나를 계속 사용합니다.

```tcl
## Clock 125 MHz
set_property -dict { PACKAGE_PIN K17 IOSTANDARD LVCMOS33 } [get_ports { clk }]
create_clock -add -name sys_clk_pin -period 8.000 -waveform {0 4} [get_ports { clk }]

## Switches
set_property -dict { PACKAGE_PIN G15 IOSTANDARD LVCMOS33 } [get_ports { sw[0] }]
set_property -dict { PACKAGE_PIN P15 IOSTANDARD LVCMOS33 } [get_ports { sw[1] }]
set_property -dict { PACKAGE_PIN W13 IOSTANDARD LVCMOS33 } [get_ports { sw[2] }]
set_property -dict { PACKAGE_PIN T16 IOSTANDARD LVCMOS33 } [get_ports { sw[3] }]

## Buttons
set_property -dict { PACKAGE_PIN K18 IOSTANDARD LVCMOS33 } [get_ports { btn[0] }]
set_property -dict { PACKAGE_PIN P16 IOSTANDARD LVCMOS33 } [get_ports { btn[1] }]
set_property -dict { PACKAGE_PIN K19 IOSTANDARD LVCMOS33 } [get_ports { btn[2] }]
set_property -dict { PACKAGE_PIN Y16 IOSTANDARD LVCMOS33 } [get_ports { btn[3] }]

## LEDs
set_property -dict { PACKAGE_PIN M14 IOSTANDARD LVCMOS33 } [get_ports { led[0] }]
set_property -dict { PACKAGE_PIN M15 IOSTANDARD LVCMOS33 } [get_ports { led[1] }]
set_property -dict { PACKAGE_PIN G14 IOSTANDARD LVCMOS33 } [get_ports { led[2] }]
set_property -dict { PACKAGE_PIN D18 IOSTANDARD LVCMOS33 } [get_ports { led[3] }]

## RGB LED (LD6)
set_property -dict { PACKAGE_PIN V16 IOSTANDARD LVCMOS33 } [get_ports { led6_r }]
set_property -dict { PACKAGE_PIN F17 IOSTANDARD LVCMOS33 } [get_ports { led6_g }]
set_property -dict { PACKAGE_PIN M17 IOSTANDARD LVCMOS33 } [get_ports { led6_b }]
```

## 3. 예제 1: 스위치 → LED

스위치 상태를 LED에 그대로 연결합니다. 보드와 XDC를 확인하는 첫 예제입니다.

```verilog
// ex1_sw_led.v
module ex1_sw_led (
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output wire [3:0] led,
    output wire       led6_r, led6_g, led6_b
);
    assign led = sw;
    assign {led6_r, led6_g, led6_b} = 3'b000;
endmodule
```

## 4. 예제 2: 논리 게이트

`SW0`, `SW1`을 입력으로 LD0=AND, LD1=OR, LD2=XOR, LD3=NOT SW0를 표시합니다.

```verilog
// ex2_gates.v
module ex2_gates (
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output wire [3:0] led,
    output wire       led6_r, led6_g, led6_b
);
    assign led[0] = sw[0] & sw[1];
    assign led[1] = sw[0] | sw[1];
    assign led[2] = sw[0] ^ sw[1];
    assign led[3] = ~sw[0];
    assign {led6_r, led6_g, led6_b} = 3'b000;
endmodule
```

## 5. 예제 3: 2비트 가감산기

A=`SW[1:0]`, B=`SW[3:2]`입니다. 평소에는 A+B, `BTN0`을 누르면 A−B를 `LD[2:0]`에 표시합니다. 뺄셈 결과가 음수면 3비트 2의 보수로 나타납니다(1−2 = `111`).

```verilog
// ex3_addsub.v
module ex3_addsub (
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output wire [3:0] led,
    output wire       led6_r, led6_g, led6_b
);
    wire [2:0] a = {1'b0, sw[1:0]};
    wire [2:0] b = {1'b0, sw[3:2]};

    assign led = {1'b0, btn[0] ? (a - b) : (a + b)};
    assign {led6_r, led6_g, led6_b} = 3'b000;
endmodule
```

## 6. 예제 4: 1초 카운터

125 MHz를 세어 1초마다 4비트 값을 1씩 올립니다. `BTN0`은 리셋입니다. 분주한 신호를 클럭으로 쓰지 않고 **클럭 인에이블(tick)** 방식을 사용합니다.

```verilog
// ex4_counter.v
module ex4_counter #(
    parameter CLK_HZ = 125_000_000
)(
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output reg  [3:0] led = 4'd0,
    output wire       led6_r, led6_g, led6_b
);
    reg [26:0] cnt      = 27'd0;
    reg [1:0]  rst_sync = 2'b00;
    wire       rst  = rst_sync[1];
    wire       tick = (cnt == CLK_HZ - 1);

    always @(posedge clk)
        rst_sync <= {rst_sync[0], btn[0]};

    always @(posedge clk) begin
        if (rst) begin
            cnt <= 27'd0;
            led <= 4'd0;
        end else if (tick) begin
            cnt <= 27'd0;
            led <= led + 1'b1;
        end else begin
            cnt <= cnt + 1'b1;
        end
    end

    assign {led6_r, led6_g, led6_b} = 3'b000;
endmodule
```

## 7. 예제 5: 디바운스와 버튼 카운터

`BTN0`은 +1, `BTN1`은 −1, `BTN3`은 리셋입니다. 버튼 입력은 2단 동기화 후 10 ms 동안 유지될 때만 반영하고, 눌리는 순간 1클럭 펄스를 만듭니다.

```verilog
// debounce.v  (예제 5에서 사용)
module debounce #(
    parameter STABLE = 1_250_000          // 10 ms @ 125 MHz
)(
    input  wire clk,
    input  wire din,
    output reg  pulse = 1'b0              // 눌림 순간 1클럭 High
);
    reg [1:0]  sync  = 2'b00;
    reg        state = 1'b0;
    reg [20:0] cnt   = 21'd0;

    always @(posedge clk) begin
        sync  <= {sync[0], din};
        pulse <= 1'b0;
        if (sync[1] == state) begin
            cnt <= 21'd0;
        end else if (cnt == STABLE - 1) begin
            cnt   <= 21'd0;
            state <= sync[1];
            pulse <= sync[1];
        end else begin
            cnt <= cnt + 1'b1;
        end
    end
endmodule
```

```verilog
// ex5_btn_counter.v
module ex5_btn_counter #(
    parameter STABLE = 1_250_000
)(
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output reg  [3:0] led = 4'd0,
    output wire       led6_r, led6_g, led6_b
);
    wire up, down, rst;

    debounce #(.STABLE(STABLE)) u_up   (.clk(clk), .din(btn[0]), .pulse(up));
    debounce #(.STABLE(STABLE)) u_down (.clk(clk), .din(btn[1]), .pulse(down));
    debounce #(.STABLE(STABLE)) u_rst  (.clk(clk), .din(btn[3]), .pulse(rst));

    always @(posedge clk) begin
        if      (rst)  led <= 4'd0;
        else if (up)   led <= led + 1'b1;
        else if (down) led <= led - 1'b1;
    end

    assign {led6_r, led6_g, led6_b} = 3'b000;
endmodule
```

## 8. 예제 6: 흐르는 LED

`SW[1:0]`으로 속도(0.5 / 0.25 / 0.125 / 0.0625초), `SW2`로 방향을 정합니다. `BTN0`은 리셋입니다.

```verilog
// ex6_running_led.v
module ex6_running_led #(
    parameter BASE = 62_500_000           // 0.5 s @ 125 MHz
)(
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output reg  [3:0] led = 4'b0001,
    output wire       led6_r, led6_g, led6_b
);
    reg [25:0] cnt = 26'd0;
    reg [3:0]  sw_s0 = 4'd0, sw_s1 = 4'd0;
    reg [1:0]  rst_sync = 2'b00;
    wire [25:0] limit = BASE >> sw_s1[1:0];
    wire        tick  = (cnt >= limit - 1);

    always @(posedge clk) begin
        sw_s0    <= sw;
        sw_s1    <= sw_s0;
        rst_sync <= {rst_sync[0], btn[0]};
    end

    always @(posedge clk) begin
        if (rst_sync[1]) begin
            cnt <= 26'd0;
            led <= 4'b0001;
        end else if (tick) begin
            cnt <= 26'd0;
            led <= sw_s1[2] ? {led[0], led[3:1]} : {led[2:0], led[3]};
        end else begin
            cnt <= cnt + 1'b1;
        end
    end

    assign {led6_r, led6_g, led6_b} = 3'b000;
endmodule
```

## 9. 예제 7: RGB LED PWM

`SW0`=R, `SW1`=G, `SW2`=B를 켭니다. `SW3`을 올리면 밝기가 서서히 변하는 숨쉬기 효과가 나옵니다. RGB LED는 매우 밝아서 듀티를 최대 약 25%로 제한했습니다.

```verilog
// ex7_rgb_pwm.v
module ex7_rgb_pwm (
    input  wire       clk,
    input  wire [3:0] sw,
    input  wire [3:0] btn,
    output wire [3:0] led,
    output reg        led6_r = 1'b0, led6_g = 1'b0, led6_b = 1'b0
);
    reg [27:0] cnt = 28'd0;
    always @(posedge clk) cnt <= cnt + 1'b1;

    wire [7:0] pwm  = cnt[15:8];                            // 약 1.9 kHz
    wire [7:0] ramp = cnt[27] ? ~cnt[26:19] : cnt[26:19];   // 삼각파, 주기 약 2.1초
    wire [7:0] duty = sw[3] ? {2'b00, ramp[7:2]} : 8'd32;
    wire       on   = (pwm < duty);

    always @(posedge clk) begin
        led6_r <= sw[0] & on;
        led6_g <= sw[1] & on;
        led6_b <= sw[2] & on;
    end

    assign led = sw;
endmodule
```

## 10. 시뮬레이션 (예제 5 테스트벤치)

시뮬레이션 시간을 줄이기 위해 `STABLE`을 4로 낮춥니다.

```verilog
// tb_ex5.v
`timescale 1ns / 1ps
module tb_ex5;
    reg        clk = 1'b0;
    reg  [3:0] btn = 4'd0;
    wire [3:0] led;
    wire       r, g, b;

    ex5_btn_counter #(.STABLE(4)) dut (
        .clk(clk), .sw(4'd0), .btn(btn), .led(led),
        .led6_r(r), .led6_g(g), .led6_b(b)
    );

    always #4 clk = ~clk;                 // 125 MHz

    task press(input integer n);
        begin
            btn[n] = 1'b1; #16;           // 바운스
            btn[n] = 1'b0; #16;
            btn[n] = 1'b1; #100;          // 안정된 눌림
            btn[n] = 1'b0; #100;
        end
    endtask

    initial begin
        press(0); press(0); press(0);
        $display("up x3   : led=%0d (expect 3)", led);
        press(1);
        $display("down x1 : led=%0d (expect 2)", led);
        press(3);
        $display("reset   : led=%0d (expect 0)", led);
        $finish;
    end
endmodule
```

## 11. 실습 과제

1. 예제 3을 4비트 결과와 부호 표시(RGB 빨강)로 확장해 보세요.
2. 예제 6을 좌우로 왕복하는 동작으로 바꿔 보세요.
3. 예제 5의 디바운스를 제거했을 때 카운트가 어떻게 달라지는지 관찰해 보세요.
