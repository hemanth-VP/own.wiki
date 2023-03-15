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

* When the clock pulse goes to 1, the slave is isolated; J and K inputs may affect the state of the system. The slave flip-flop is isolated until the CP goes to 0. When the CP goes back to 0, information is passed from the master flip-flop to the slave and output is obtained.
