## Contents

1. <a href="#Flow">Flow Chart</a>
1. <a href="#SequenceDiagram">Sequence Diagram</a>
1. <a href="#CircuitBreaker">Circuit Breaker</a>
1. <a href="#Isolation">Isolation</a>
1. <a href="#Threads">Threads & Thread Pools</a>
1. <a href="#RequestCollapsing">Request Collapsing</a>
1. <a href="#RequestCaching">Request Caching</a>

<a name='Flow'/>

## Flow Chart

<a href="images/hystrix-command-flow-chart.png">[[images/hystrix-command-flow-chart-640.png]]
_(Click for larger view)_ </a>

The following sections will explain this flow in greater detail:

1. <a href="#flow1">Construct a `HystrixCommand` or `HystrixObservableCommand` Object</a>
1. <a href="#flow2">Execute the Command</a>
1. <a href="#flow3">Is the Response Cached?</a>
1. <a href="#flow4">Is the Circuit Open?</a>
1. <a href="#flow5">Is the Thread Pool/Queue/Semaphore Full?</a>
1. <a href="#flow6">`HystrixObservableCommand.construct()` or `HystrixCommand.run()`</a>
1. <a href="#flow7">Calculate Circuit Health</a>
1. <a href="#flow8">Get the Fallback</a>
1. <a href="#flow9">Return the Successful Response</a>

<a name="flow1" />

### 1. Construct a `HystrixCommand` or `HystrixObservableCommand` Object


<a name="flow2" />

### 2. Execute the Command


<a name="flow3" />

### 3. Is the Response Cached?


<a name="flow4" />

### 4. Is the Circuit Open?

<a name="flow5" />

### 5. Is the Thread Pool/Queue/Semaphore Full?


<a name="flow6" />

### 6. `HystrixObservableCommand.construct()` or `HystrixCommand.run()`


### 7. Calculate Circuit Health


<a name="flow8" />

### 8. Get the Fallback


<a name="flow9" />

### 9. Return the Successful Response

<a name='SequenceDiagram'/>

## Sequence Diagram


<a name='CircuitBreaker'/>

## Circuit Breaker



<a name='Isolation'/>

## Isolation

<a name='Threads'/>

### Threads & Thread Pools


#### Benefits of Thread Pools

#### Drawbacks of Thread Pools


### Semaphores


<a name='RequestCollapsing'/>

## Request Collapsing

### Sequence Diagram

### Why Use Request Collapsing?


#### Global Context (Across All Tomcat Threads)

#### Object Modeling and Code Complexity


## Request Caching

