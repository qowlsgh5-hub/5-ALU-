# 5-ALU-
코드<br>
---

<details>
  <summary>ALU.v코드</summary>
  
```verilog
// CH2_ALU.v

module ALU(
    input  wire       [4:0] SEL,       // SELECT
    input  wire             CARRYIN,   // CARRY
    input  wire       [3:0] A, B,      // DATA IN
    output reg        [3:0] Z          // DATA OUT
);

    reg [2:0] SEL_ARITH;
    reg [3:0] LOGICUNIT;
    reg [3:0] ARITHUNIT;
    reg [3:0] ALU_NOSHIFT;

    always @(SEL, A, B, CARRYIN) begin
        SEL_ARITH = {SEL[1:0], CARRYIN};

        case (SEL_ARITH)
            3'b000: ARITHUNIT = A;
            3'b001: ARITHUNIT = A + 1'b1;
            3'b010: ARITHUNIT = A + B;
            3'b011: ARITHUNIT = A + B + 1'b1;
            3'b100: ARITHUNIT = A + (~B);
            3'b101: ARITHUNIT = A - B;
            3'b110: ARITHUNIT = A - 1'b1;
            3'b111: ARITHUNIT = A;
            default: ARITHUNIT = 4'bx;
        endcase

        case (SEL[1:0])
            2'b00: LOGICUNIT = A & B;
            2'b01: LOGICUNIT = A | B;
            2'b10: LOGICUNIT = A ^ B;
            2'b11: LOGICUNIT = ~A;
            default: LOGICUNIT = 4'bx;
        endcase

        if (SEL[2] == 1'b1)
            ALU_NOSHIFT = LOGICUNIT;
        else
            ALU_NOSHIFT = ARITHUNIT;

        case (SEL[4:3])
            2'b00: Z = ALU_NOSHIFT;                 // NO SHIFT
            2'b01: Z = {ALU_NOSHIFT[2:0], 1'b0};    // LEFT SHIFT
            2'b10: Z = {1'b0, ALU_NOSHIFT[3:1]};    // RIGHT SHIFT
            2'b11: Z = 4'b0000;
            default: Z = 4'bx;
        endcase
    end
endmodule

```

</details>

<br>

<details>
<summary>테스트벤치(tb_ALU.v) 코드</summary>
  
```verilog
//tb_ALU
`timescale 1ns/1ps

module tb_ALU;

    reg  [4:0] SEL;
    reg        CARRYIN;
    reg  [3:0] A, B;
    wire [3:0] Z;

    integer errors = 0;

    ALU dut (
        .SEL(SEL),
        .CARRYIN(CARRYIN),
        .A(A),
        .B(B),
        .Z(Z)
    );

    task check;
        input [4:0] t_sel;
        input       t_cin;
        input [3:0] t_a;
        input [3:0] t_b;
        input [3:0] exp;
        begin
            SEL     = t_sel;
            CARRYIN = t_cin;
            A       = t_a;
            B       = t_b;
            #10;

            if (Z !== exp) begin
                $display("FAIL sel=%b cin=%b a=%h b=%h : got=%h exp=%h",
                         t_sel, t_cin, t_a, t_b, Z, exp);
                errors = errors + 1;
            end else begin
                $display("PASS sel=%b cin=%b a=%h b=%h : z=%h",
                         t_sel, t_cin, t_a, t_b, Z);
            end
        end
    endtask

    initial begin
        //ARCHIMETIC : S4S3=00, S2=0 (A=1010, B=0011)
        check(5'b00000, 1'b0, 4'hA, 4'h3, 4'hA); // S1S0=00, Cin=0 : Z <= A (전달)
		  check(5'b00000, 1'b1, 4'hA, 4'h3, 4'hA +1); // S1S0=00, Cin=1 : Z <= A + 1 (증가)
		  check(5'b00001, 1'b0, 4'hA, 4'h3, 4'hA+3); // S1S0=01, Cin=0 : Z <= A + B (덧셈)
		  check(5'b00001, 1'b1, 4'hA, 4'h3, 4'hA+3+1);   // S1S0=01, Cin=1 : Z <= A + B + 1
		  
		  check(5'b00010, 1'b0, 4'hA, 4'h3, 4'hA+(~4'h3));  // S1S0=10, Cin=0 : Z <= A + ~B (1의 보수 더하기)
		  check(5'b00010, 1'b1, 4'hA, 4'h3, 4'hA-3); // S1S0=10, Cin=1 : Z <= A + ~B + 1 = A - B (뺄셈)
         
        check(5'b00011, 1'b0, 4'hA, 4'h3, 4'hA-1); // S1S0=11, Cin=0 : Z <= A - 1 (감소)
        check(5'b00011, 1'b1, 4'hA, 4'h3, 4'hA); // S1S0=11, Cin=1 : Z <= A (전달)
         

        //LOGIC리: S4S3=00, S2=1
		  
        check(5'b00100, 1'b0, 4'hA, 4'h3, 4'h2); // S1S0=00 : Z <= A & B (AND)
        check(5'b00101, 1'b0, 4'hA, 4'h3, 4'hB); // S1S0=01 : Z <= A | B (OR)
		  check(5'b00110, 1'b0, 4'hA, 4'h3, 4'h9); // S1S0=10 : Z <= A ^ B (XOR)
		  check(5'b00111, 1'b0, 4'hA, 4'h3, ~4'hA); // S1S0=11 : Z <= ~A (NOT)
		 
         
        

        //SHIFTER터: ALU_NOSHIFT를 이동
        check(5'b01001, 1'b0, 4'hA, 4'h3, 4'hA); // S4S3=01 : (A+B=1101) 좌측 이동 -> 1010
        check(5'b01110, 1'b0, 4'hA, 4'h3, 4'h2); // S4S3=01 : (A^B=1001) 좌측 이동 -> 0010
        check(5'b10011, 1'b0, 4'hA, 4'h3, 4'h4); // S4S3=10 : (A-1=1001) 우측 이동 -> 0100
        check(5'b10100, 1'b0, 4'hA, 4'h3, 4'h1); // S4S3=10 : (A&B=0010) 우측 이동 -> 0001
        check(5'b11001, 1'b0, 4'hA, 4'h3, 4'h0); // S4S3=11 : Z <= 0000 (클리어)

        if (errors == 0)
            $display("ALL TESTS PASSED");
        else
            $display("%0d TEST(S) FAILED", errors);

        $finish;
    end

endmodule

```
</details>

배선
---
| 포트 이름 | 핀 번호 | 하드웨어 설명 | 포트 이름 | 핀 번호 | 하드웨어 설명 | 
|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
| SEL[4] | T6 | BUS SW1 |  B[3] | W3 | SW5 | 
| SEL[3] | V1 | BUS SW2 | B[2] | W2| SW6 | 
| SEL[2] | U7 | BUS SW3|  B[1] | W1 | SW7 | 
| SEL[1] | U6 | BUS SW4|  B[0] | V7 | SW8 | 
| SEL[0] | U5 | BUS SW5 | CARRYIN | Y4 | SW9 | 
| A[3] | V4 | SW1 | Z[3] | AE11 | LED1 | 
| A[2] | V3 | SW2 | Z[2] | AE10 | LED2 | 
| A[1] | V2 | SW3 | Z[1] | AF9 | LED3 | 
| A[0] | W4 | SW4 | Z[0] | AF8 | LED4 | 


기능
---
| S4 | S3 | S2 | S1 | S0 | Cin | 동작 | 기능 | 관련장치 |
|:--:|:--:|:--:|:--:|:--:|:--:|------|------|----------|
| 0 | 0 | 0 | 0 | 0 | 0 | Z <= A | 전달 A | 산술 |
| 0 | 0 | 0 | 0 | 0 | 1 | Z <= A + 1 | 증가 A | 산술 |
| 0 | 0 | 0 | 0 | 1 | 0 | Z <= A + B | 덧셈 | 산술 |
| 0 | 0 | 0 | 0 | 1 | 1 | Z <= A + B + 1 | 캐리 더하기(A+B+Cin) | 산술 |
| 0 | 0 | 0 | 1 | 0 | 0 | Z <= A + /B | 1의 보수 더하기 | 산술 |
| 0 | 0 | 0 | 1 | 0 | 1 | Z <= A + /B + 1 | 뺄셈(A-B) | 산술 |
| 0 | 0 | 0 | 1 | 1 | 0 | Z <= A - 1 | 감소 A | 산술 |
| 0 | 0 | 0 | 1 | 1 | 1 | Z <= A | 전달 A | 산술 |
| 0 | 0 | 1 | 0 | 0 | - | Z <= A AND B | AND | 논리 |
| 0 | 0 | 1 | 0 | 1 | - | Z <= A OR B | OR | 논리 |
| 0 | 0 | 1 | 1 | 0 | - | Z <= A XOR B | XOR | 논리 |
| 0 | 0 | 1 | 1 | 1 | - | Z <= /A | A의 부정(NOT) | 논리 |
| 0 | 0 | - | - | - | - | Z <= A | 전달(무이동) | 쉬프터 |
| 0 | 1 | - | - | - | - | Z <= shl A | 좌측 이동 A | 쉬프터 |
| 1 | 0 | - | - | - | - | Z <= shr A | 우측 이동 A | 쉬프터 |
| 1 | 1 | - | - | - | - | Z <= 0 | 전달 0(클리어) | 쉬프터 |

계산순서는 쉬프터가 뒤로, 쉬프터는 S2~S0에 의한 연산이 다 끝난 결과에 작동함



테스트벤치 결과
---
결과(error값) 확인을 위해서 run -all로 돌리고 결과 제대로 나옴<br>
<img width="966" height="409" alt="image" src="https://github.com/user-attachments/assets/42580947-5d21-4af4-a152-b763c1b8276f" />

