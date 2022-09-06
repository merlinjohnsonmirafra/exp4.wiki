# Clocking Block  

The clocking block is defined that the mechanism to  synchronize sampling and driving of input and output signal with respect to clock event. It is  quite useful to use clocking blocks inside a testbench to avoid race condition in simulation. We can make  timing  explicitly when signals are synchronous to a particular clock.    

## **Clocking block terminologies**  

**1. Clocking event**  

The event specification used to synchronize the clocking block, @(posedge clk) is the clocking event.

**2. Clocking signal**  

Signals sampled and driven by the clocking block, from_DUT and to_DUT are the clocking signals,  

**3. Clocking skew**  

Clocking skew specifies  with respect to at which input and output clocking signals are to be sampled or driven respectively. A skew must be a constant expression and can be specified as a parameter.   

**Input and Output skews**  

The default input skew and output skew is declared  like this,  `default input #1step output #0;` .Here default input skew takes #1step delay for getting the stable input for sampling process. After getting the stable output only the sampling the inputs to be done. The output skew takes only #0 delay means that we get the stable output at the current time slot itself.    

![image](https://user-images.githubusercontent.com/110484152/188549973-1030d92b-3525-460f-a83a-eb51cc694689.png)


**Syntax**    

`clocking cb @(posedge clk);`  
`default input #1step output #0;`  
`input  from_Dut;`  
`output to_Dut;`  
`endclocking`  

**Example**  

`clocking cb @(posedge clk);`  
`default input #1 output #2;`  
`input  ;`  
`output ;`  
`endclocking`  

**Output**      








