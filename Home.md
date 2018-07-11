# Design a Computer
  本项目使用vivado2018.2进行开发，使用的开发板为EGO1。实现了16条MIPS指令，并用这些指令实现二叉树中序遍历的功能。CPU的设计、测试与[voldemortX](https://github.com/voldemortX/design_a_computer/wiki)共同完成。

## 指令集
<table id="mips">
    <tr>
        <td align="center">指令</td>
        <td align="center">op</td>
        <td align="center" colspan="5">格式</td>
    </tr>
    <tr>
        <td align="center">add</td>
        <td align="center">000000</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center">rd(rs+rt)</td>
        <td align="center">00000</td>
        <td align="center">100000</td>
    </tr>
    <tr>
        <td align="center">or</td>
        <td align="center">000000</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center">rd(rs|rt)</td>
        <td align="center">00000</td>
        <td align="center">100101</td>
    </tr>
    <tr>
        <td align="center">sub</td>
        <td align="center">000000</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center">rd(rs-rt)</td>
        <td align="center">00000</td>
        <td align="center">100010</td>
    </tr>
    <tr>
        <td align="center">xor</td>
        <td align="center">000000</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center">rd(rs^rt)</td>
        <td align="center">00000</td>
        <td align="center">100110</td>
    </tr>
    <tr>
        <td align="center">addi</td>
        <td align="center">001000</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">imm16</td>
    </tr>
    <tr>
        <td align="center">andi</td>
        <td align="center">001100</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">imm16</td>
    </tr>
    <tr>
        <td align="center">xori</td>
        <td align="center">001110</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">imm16</td>
    </tr>
    <tr>
        <td align="center">bne</td>
        <td align="center">000101</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">offset16</td>
    </tr>
    <tr>
        <td align="center">beq</td>
        <td align="center">000100</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">offset16</td>
    </tr>
    <tr>
        <td align="center">sw</td>
        <td align="center">101011</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">imm16</td>
    </tr>
    <tr>
        <td align="center">lw</td>
        <td align="center">100011</td>
        <td align="center">rs</td>
        <td align="center">rt</td>
        <td align="center" colspan="4">imm16</td>
    </tr>
    <tr>
        <td align="center">j</td>
        <td align="center">000010</td>
        <td align="center" colspan="5">target26</td>
    </tr>
    <tr>
        <td align="center">jal</td>
        <td align="center">000011</td>
        <td align="center" colspan="5">target26</td>
    </tr>
    <tr>
        <td align="center">jr</td>
        <td align="center">000000</td>
        <td align="center">rs</td>
        <td align="center" colspan="3">000000000000000(15)</td>
        <td align="center">001000</td>
    </tr>
    <tr>
        <td align="center">sll</td>
        <td align="center">000000</td>
        <td align="center">00000</td>
        <td align="center">rt</td>
        <td align="center">rd</td>
        <td align="center">shamt5</td>
        <td align="center">000000</td>
    </tr>
    <tr>
        <td align="center">srl</td>
        <td align="center">000000</td>
        <td align="center">00000</td>
        <td align="center">rt</td>
        <td align="center">rd</td>
        <td align="center">shamt5</td>
        <td align="center">000010</td>
    </tr>
</table>