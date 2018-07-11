# Design a Computer
>本项目使用vivado2018.2进行开发，使用的开发板为EGO1。实现了16条MIPS指令，并用这些指令实现二叉树中序遍历的功能。CPU的设计、测试与[voldemortX](https://github.com/voldemortX/design_a_computer/wiki)共同完成。

## 实现内容
### 指令集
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

### 功能
* 输入：  
  * 内存中事先保存好一棵二叉树，每个节点至少包括3个域：指向左子树的指针、指向右子树的指针、一个ASCII码值表示的字母(互不相同)  
  * 按中“中”键开始运行程序  
* 处理：  
  * 对该二叉树进行中序遍历
* 输出：  
  * 处理完毕，数码管显示"in"  
  * 从结果序列的第1项开始，每按一次“右”键，数码管依次向后显示下一个结点的字母，按“左”键可回看之前的各项  

## 设计
### 数据通路图
![数据通路图]