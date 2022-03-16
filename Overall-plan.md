# Week 1

_No Elixir programming this week; 90% motivation. (There will be a whizzo segment of shell pipeline magic._
 
### Objectives
* get to know each other
* outline what's coming in course
* understand and differentiate the terms *procedural*, *object-oriented*, and *functional* programming
* appreciate the power of function composition
* understand motivation for immutable data

### Aims
* concept that all programs transform things: stimulus-response
* parallelism is the new normal, and it is difficult with mutable data

### Activities
* Paper bank simulation to illustrate race conditions
* shortest word containing all six vowels

-----------------------------------------------------------------------


# Week 2: Transformation and Composition

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

### Aims

### Activities

-----------------------------------------------------------------------


# Week 3: Recursion

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

### Aims

### Activities

-----------------------------------------------------------------------

# Week 4: Maintaining State When You Can't Change Data

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

### Aims

### Activities

-----------------------------------------------------------------------

# Week 5: Writing a Web Application

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

### Aims

### Activities


-----------------------------------------------------------------------

# Week 6: Deploy to thw Web & Wrapup

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

### Aims

### Activities

-----------------------------------------------------------------------

# Week 2: Transformation and Composition

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

### Aims

### Activities


-----------------------------------------------------------------------




### Flow
* introductions
  * about me
  * about each of them: name, why interested, prev. experience

* objective of next 6 weeks
  * want to give you a taste of different styles of programming, with emphasis on functional
  * you'll think about programming in a different way
  * you'll write a server-based web application and deploy to the web

* any questions?

* discussion: Why do we write programs?
 
  "to get something done" -- what is "something"?
  Program has to produce something, typically in response to something external.

* in

~~~
cat /usr/share/dict/words | grep u | grep o | grep i | grep e | grep a | grep y | awk '{print length($0), $0}' | sort -n | head
~~~