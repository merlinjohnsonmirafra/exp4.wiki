# Clocking Block  

The clocking block is defined that the mechanism to  synchronize sampling and driving of input and output signal with respect to clock event. It is  quite useful to use clocking blocks inside a testbench to avoid race condition in simulation. We can make  timing  explicitly when signals are synchronous to a particular clock.    

## **Clocking block terminologies**  

**1. Clocking event**  

The event specification used to synchronize the clocking block, @(posedge clk) is the clocking event.

**2. Clocking signal**  

Signals sampled and driven by the clocking block, from_DUT and to_DUT are the clocking signals,  

**3. Clocking skew**  

Clocking skew specifies the moment (w.r.t clock edge) at which input and output clocking signals are to be sampled or driven respectively. A skew must be a constant expression and can be specified as a parameter.  

In the above example, the delay values #1 and #2 are clocking skews.  

**Input and Output skews**

**Syntax**    

`clocking cb @(posedge clk);`  
`default input #1 output #2;`  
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








