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
* demo final app


-----------------------------------------------------------------------


# Week 2: Transformation and Composition

_We'll be messing around in IEx, playing with function composition. Then we'll write the start of our WordChain app._

### Objectives

* Start to build an intuition about computation can be decomposed into a pipeline of small steps
* State to think about state as something passed, not something kept

### Aims

* Find and locate Elixir built-in libraries and their functions
* Learn some Elixir syntax by using it
* Work through the analysis of producing the trigram dictionary given a file name

### Activities

* Basic IEx: Start, stop, cmd line editing
* Tab completion, getting help
* ~~~
  import String
  upcase("hello")
  reverse("hello")
  codepoints("hello")
  ~~~
* ~~~
  codepoints(reverse(upcase("hello")))
  ~~~
* ~~~
  "hello" |> upcase
  "Hello" |> reverse
  "hello" |> upcase |> reverse |> codepoints
  ~~~

* Exit and reenter iex. Uparrow, and it fails. Explain that you. normally write String.codepoints etc, but
  import means you don't have to.

* Start implementing trigrams. Explain what we're after: filename ->  Map<[w1,w2], w3>. Discussion of steps. 

* mix new word_chain

* edit code directly into lib/word_chain.ex


-----------------------------------------------------------------------


# Week 3: Collections Recursion

_Finish off week2 if we ran out of time. Then show how we don't need no sinkin' loops._

### Objectives
* Stop thinking of iteration as something you do. Instead, it is simply a transformation on the contents of something. 
* understand map and reduce
* write the CLI driver for WordChain


### Aims
* When  working with enumerable things:
  * show how `map` applies a function to elements of a collection
  * show how `reduce` combines elements of a collection
* When working with other repetitive things (such as user input, can use recursion)

### Activities
* Show anon function notations in IEx
* Use map on some lists
* Show shortcut function notation equivalents
* Sum a list with fold and explicit accumulator
* Product --"--
* Both sum an product using a tuple accumulator

* Think about 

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

# Week 6: Deploy to the Web & Wrapup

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