##  Master-Slave Flipflop

### Race Around Condition

![](https://qph.fs.quoracdn.net/main-qimg-64d10fb322c162d9d798d9d71ad26b13)

A race-around condition is a type of timing problem that can occur in a JK flip-flop when the inputs change too quickly, caused by  the output when it  oscillates rapidly between two states. This condition can occur when the J and K inputs of the flip-flop are both high, causing the output to toggle rapidly between 1 and 0.
This may result in the flipflop being unstable or uncertain.

To overcome the race-around condition, various techniques can be used, including using different types of flipflops like Master-Slave.

### What is Master-slave flipflop?

<img src="https://media.geeksforgeeks.org/wp-content/uploads/flipflop-1.jpg" alt="ms" width="700" height="400">

A Master-Slave flip-flop is a type of digital circuit that is used for storing binary data. It consists of two latches or flip-flops connected together in a way that allows them to operate as a single unit. So, in a Master-Slave flip-flop, the slave flip-flop is designed to obey or follow the master flip-flop.

![](https://media.tenor.com/Os5NENV4hsIAAAAM/spongebob-yes-master.gif)

The "master" flipflop is controlled by an input signal called the "clock," and it sets or resets the output based on the state of the input signal. The "slave" flipflop is connected to the output of the master flipflop and also controlled by the clock signal. It captures and holds the value of the master's output when the clock signal transitions from one state to another.

### Why? and How?

Master-Slave flipflops are mainly used to avoid the timing problems associated with JK flip-flops, such as the possibility of race conditions that can occur when both inputs change simultaneously.

When the clock signal transitions from low to high, the master flip-flop latches the input data and sets its output, while the slave flip-flop remains in its previous state. Then, when the clock signal transitions from high to low, the slave flip-flop captures the output of the master flip-flop, and its output updates to the same state as the master flip-flop.

By using this master-slave arrangement, the flip-flop avoids race conditions and provides a more reliable and predictable behavior than simple latches or flip-flops.

### Working 

![sequential-seq14](https://user-images.githubusercontent.com/114757994/225327323-a00b3877-123d-4ff6-b657-eb52f1e7b748.gif)


* When the clock pulse goes to 1, the slave is isolated; J and K inputs may affect the state of the system. The slave flip-flop is isolated until the CP goes to 0. When the CP goes back to 0, information is passed from the master flip-flop to the slave and output is obtained.
* Firstly the master flip flop is positive edge triggered and the slave flip flop is negative edge triggered, so the master responds before the slave.

![image](https://user-images.githubusercontent.com/114757994/225331931-477cbb5f-9214-4f4b-b59b-c85c5dde144e.png)


* When J = 0, K = 0, there will be no change in the output with or without clock pulse.

* When J = 1, K = 0, and clock pulse is on positive edge, the output of master flip flop Q is set as high, and when the negative edge of the clock arrives, the output of master flip flop passes through the slave flip flop and produce output.

* When J = 0, K = 1, and clock pulse is one positive edge, the output of master flip flop Q is set as low and Q’ is set as high, when the negative clock edge arrives the Q’ output of the master flip flop feed into the slave flip flop, and that causes to set the output of the slave Q as low.

* When J = K = 1, then at the positive edge of the clock pulse, the master flip flop toggles (means the change of the previous state into its opposite state), and at the negative edge of the clock pulse, the slave flip flop toggles.

![](https://www.allaboutelectronics.org/wp-content/uploads/2022/07/Master-Slave-Flip-Flop_4.png)

### Applications of Master-Slave flipflops

### 1. Counters : 

![](https://www.elprocus.com/wp-content/uploads/2015/09/Electronic-Counter.jpg)

Counters are used in many electronic devices, including digital clocks, timers, and frequency dividers. In these devices, Master-Slave JK flip-flops are used to store and update the count value.

### 2. Memory Chips :

<img src="https://eus-www.sway-cdn.com/s/sS2XFLWxPC25n1ml/images/3YUVIrx5havSr0?quality=1080&isThumbnail=True" alt="ms" width="400" height="300">

Memory chips are used to store binary data for a short period. RAM (Random Access Memory) chips use Master-Slave JK flip-flops to store and retrieve data.

### 3. Digital Signal Processors (DSPs): 

<img src="https://www.kenresearch.com/blog/wp-content/uploads/2021/06/Global-Digital-Signal-Processor-Market.jpg" alt="ms" width="400" height="300">

DSPs are used to process digital signals in real-time. In these devices, Master-Slave JK flip-flops are used in the pipelining and sequencing of digital signal processing operations.


// Code your testbench here
// or browse Examples
virtual class fifo #(parameter DEPTH=16);
  
  pure virtual function void write();
    pure virtual  function void read();
  pure virtual  function void is_full();
  pure virtual function void is_empty();
   // pure virtual function peek() ;
  
  
    
endclass


class fifo_imp extends fifo;
  bit wr_en;
  bit rd_en;
  
  rand bit[DEPTH-2:0] data_in;
  int count;
int arr[100];
 
  constraint c1{ data_in >0 ;data_in<1000;}
  
  
virtual function void write(); 
    bit wr_en =1;
    
    
  foreach(arr[i]) 
      arr[i] = data_in ;
    //$display("arr= %0d" ,arr[i]);
 
   count++;
  $display("writing data");
  $display("data in = %0d" ,data_in);
 
  
  endfunction
  
  
  virtual function void read();
   bit rd_en = 1;
   count--;
    $display("data is read" );
 endfunction
  
  
  
 virtual function void is_full();
  //  bit wr_en = 1;
   // bit rd_en = 0;
  // count=0;
 //  if(wr_en==1 && rd_en ==0) 
  // count++;
    if(count == DEPTH) begin
      $display("fifo is full");
      $display("--------------------------------------");
      $display("fifo overflow");
     $display("--------------------------------------");
      
   end
  
 endfunction
  
  
    virtual function void is_empty();
       // bit wr_en = 0;
       // bit rd_en = 1;
       //  count = DEPTH;
      // if(wr_en==0 && rd_en ==1) 
    // count--;
       if(count == 'd0) begin
         $display("fifo is empty");
         $display("--------------------------------------");
   end
       
       
     endfunction
  
endclass
  
    class fifowith_peek extends fifo_imp;
      
     
      //int arr[100];

  function void peek();
      
     
    
      bit[DEPTH-1:0] data_out;
 
    if(count==0) begin
   foreach(arr[i]) 
     data_out = arr[i];
     $display("data out = %0d",data_out);
    end
        endfunction 
    
    endclass
  
  module abc;
    fifo_imp f1;
    fifowith_peek f2;
    initial begin
      f1=new;
      f2=new;
      f1=f2;
      repeat(20) begin
      f1.randomize();
      
      f1.write();
      
    
  f1.read();
  
         f2.peek();
  
      f1.is_full();
      f1.is_empty();
       
     
    
     // $display("data in = %0d" ,f1.data_in);
      end
    end
  endmodule

1] A function that takes an integer array and number 'n' as argument and fills the array with first 'n' integers.

class abc;

 
 
  function automatic int adc( ref int a[], int n);
// int n;
    a=new[n];
    foreach(a[i]) begin 
     
      a[i] = i;
      //return a[i];
  
    end
  endfunction
  
endclass
abc a1;
module ed;
   int x = 30;
  int arr[];
  initial begin 
    a1=new;

    a1.adc(arr,x);
   
    $display("  Array = %0p",arr); 
  end
endmodule 

-------------------------------------------------------------------------------------------------------------------------------------------------

2] A function that computes the remainder given two numbers 'a' and 'b' i.e. a mod b by repeated subtraction.

class abc;

  
 
  function automatic int adc( int a,b);
    int rem=a-b;
    while(rem>b) begin
      rem=adc(rem,b); // recursion
      

   end
  
   return rem;
    
  endfunction
  
endclass

abc a1;
module ed;
   int x = 100;
  int y=9;
  initial begin 
    a1=new;

------------------------------------------------------------------------------------------------------------------------------------------------

3] A function which given a number returns true if the number is prime, else false

class abc;

  
 
  function automatic int adc( int num);
    bit r;
    for(int i=2; i<=num/2;i++)
      begin 
        
        if(num%i==0) begin
          r=1;
          
          
        break;
        end
        else 
          r=0;
         
      end
          
        
    if(r==1)
      $display(" %0d is not prime",num);
    else
      $display("%0d is a prime",num);
      
    
  
    
   return 0;
    
  endfunction
  
endclass

abc a1;
module ed;
  int x;
 bit r;
  initial begin 
    a1=new;
    repeat(10) begin
      x = $urandom_range(100,1);
    void'(a1.adc(x));
    end
   
  end
endmodule 

------------------------------------------------------------------------------------------------------------------------------------------------

4]  A function which uses the fn. in 3 to fill an array with first 'n' primes.




------------------------------------------------------------------------------------------------------------------------------------------------

5] A function to reverse a char array

class ar;
  function  automatic int para(ref string x[]);
   string temp;

    int len=x.size();
    $display("%d",len);
    for(int i=0;i<len/2;i++)begin
      temp=x[i];
     
      x[i]=x[len-i-1];
      x[len-i-1]=temp;
     
      
      end
              

     endfunction
  
endclass

module rak;
  string a[]='{"rak","war","swa","hem"};

  ar ok;
  initial begin
    ok=new();
    ok.para(a);
    $display("%p",a);
  end
endmodule

-----------------------------------------------------------------------------------------------------------------------------------------------

6] Write a constraint for the array[100] to generate a values in the range from 1 to 50. b)if i want 20 value in some random indexes how will you write the constraint ?


class arrgen;
  rand int a[100];
  int i;
  constraint c1 {foreach(a[i])a[i] inside {[1:50]};}

  constraint c2 {foreach(a[i]) a[i] dist {20:=60,[1:19]:/50,[21:50]:/ 40};}

endclass

arrgen g;

 module arraygenerator;
   initial begin
     g=new();
     
      void'(g.randomize());
       
       $display("array=%p",g.a);
  
   end
 endmodule


------------------------------------------------------------------------------------------------------------------------------------------------

write a sequence which generates output has 1010.... we need to write constaint for this sequence and variable is 15 bit

class abc;
  rand bit[14:0] a;
  constraint c1{ foreach (a[i]) a[0]==1;
                foreach(a[i]) i<14 ->a[i+1] ==~a[i];
               }
endclass

module ada;
  abc a1;
  initial begin
    a1= new;
    
    repeat(5) begin
      void'(a1.randomize());
      $display("%0b",a1.a);
    end
  end
endmodule

------------------------------------------------------------------------------------------------------------------------------------------------

there is array which is randomised and it has 1000 elements and one element is not randomised how you will find it is which element and
  what location







-----------------------------------------------------------------------------------------------------------------------------------------------

Construct dynamic array with 10 elements initially. Now I want to increase its size by ‘1’ without loss of previous array

module top;
  int array[];
  initial begin
    array = new[10];
    array ='{ 1,2,3,4,5,6,7,8,9,10};
    array = new[array.size+1](array);
    array[10] = 5;
    $display(" array = %p", array);
    
  end
endmodule

------------------------------------------------------------------------------------------------------------------------------------------------

Constraint for the array[100] to generate the values in the range of 1 to 50. For the above question, I want values 10 and 20 in between

class pack;
 rand int array[100];
  constraint c1{foreach(array[i])
    
    array[i] inside { [1:50] };}
endclass
module top;
  
  pack pk = new();
  initial begin
    repeat(4)begin
      void'(pk.randomize() with { foreach(array[i]) array[i] inside {10,20};});
    $display(" array = %p", pk.array);
    end
  end
endmodule

-----------------------------------------------------------------------------------------------------------------------------------------------

Write a pseudo code to check data integrity. Elaborate on the same.
For example, let us consider a pass-through design under test(dut).
Where the dut has a bug and the provided input data does not match the received output. Data from RTL and we observe that few data has been dropped.
Assume that the input data given to the DUT is ‘hff,’h10,’h20,’h45,’hcc and the output received from the dut is ‘hff,’h20,’h45.







----------------------------------------------------------------------------------------------------------------------------------------------

















