So, I'm trying something different this time. There'll be no Keynote, and I'll try to draw diagrams when needed. 

I'm also going to split the course into two parts. In the first part, we'll be hands-on coding while we explore the basics. In the second part, we'll take when we learned and build an app (maybe WordChain, but I'm hoping for inspiration before then).

This year everyone seems to have a good amount of programming background, so I'm planning on going deeper into the subtleties, and doing it earlier.

So:

# Weeks One and Two: Getting up to speed

* Housekeeping
  * Introductions
  * How we're doing things

## Introductions

## Straight into Playtime

* download words.txt
* open IEx
  * editing
  * tab completion
  * getting help

   ~~~ elixir
   iex> words = File.stream!("words.txt")   
   ~~~

  * how many words?

   ~~~ elixir
   iex> Enum.count(words)
   279496
   ~~~

 * show me some
   ~~~ elixir
   iex> Enum.take(words, 4)
   ["AA\n", "AAH\n", "AAHED\n", "AAHING\n"]
   ~~~

 * give me a random word
   ~~~ elixir
   iex> Enum.random(words)
   "NOONERS\n"
   iex> Enum.random(words)
   "CENTUPLICATE\n"
   iex> Enum.random(words)
   "TRICYCLERS\n"
   ~~~

 * what's with the "\n"?

   ~~~ elixir
   iex> name = IO.gets "What's your name: "
   What's your name: Dave
   "Dave\n"
   ~~~
 
   ~~~ elixir
   String.trim(name)
   ~~~

** How to trim 280,000 words? We know how to trim one. All we need to do is to apply the trim function to every entry in the collection.

## Discussion: what is a function?

Lead to "input -> output"

## identify input/function/output in

* String.trim("hello\n")
* IO.gets("Your name")
* Enum.count(words)
* 1 + 2

* Is String.trim a function? No, it's the name of a function. 

~~~ elixir
iex> inc = fn a -> a+1 end
iex> int.(99)
~~~

* show function vs name

* back to our words

~~~ iex
iex> h Enum.map

iex> numbers = [ 1, 2, 3, 4 ]
iex> Enum.map(numbers, fn n -> n*2 end)
iex> ....
iex> numbers  (unchanged)
~~~

* annotate


~~~ elixir
iex> Enum.map(words, fn w -> String.trim(w) end)
iex> words = Enum.map(...)
~~~

~~~  elixir
iex> Enum.find(w1, fn w -> String.contains?(w, "MNOP") end)


iex> Enum.filter(w1, fn w -> String.contains?(w, "CAT") end)
iex> Enum.filter(w1, fn w -> String.contains?(w, "DOG") end)
~~~

* contains both

cat_words = ...
cat_and_dog = Enum.filter(cat_words)...

or

Enum.filter( Enum.filter(w1, fn w -> String.contains?(w, "DOG") end), fn w -> String.contains?(w, "DOG") end)

Ugh...

### Pipelines

~~~ elixir
String.reverse("hello")

"hello" |> String.reverse
~~~

* annotate


~~~ elixir
"hello" |> String.reverse |> String.capitalize
~~~

~~~ elixir
w1
|> Enum.filter(fn w -> String.contains?(w, "CAT") end)
|> Enum.filter(fn w -> String.contains?(w, "DOG") end)
~~~

~~~ elixir
"words.txt"
|> File.stream!
|> Enum.map(fn w -> Strimg.trim(w) end)
|> Enum.filter(fn w -> String.contains?(w, "CAT") end)
|> Enum.filter(fn w -> String.contains?(w, "DOG") end)
~~~

* Still too verbose?

`fn w -> String.trim(w) end`   can be written  `&String.trim/1'

* annotate


~~~ elixir
"words.txt"
|> File.stream!
|> Enum.map(&String.trim/1)
|> Enum.filter(fn w -> String.contains?(w, "CAT") end)
|> Enum.filter(fn w -> String.contains?(w, "DOG") end)
~~~

* still to verbose?

`fn w -> String.contains(w, "CAT") end` is `&String.contains(&1, "CAT")`

~~~ elixir
"words.txt"
|> File.stream!
|> Enum.map(&String.trim/1)
|> Enum.filter(&String.contains?(&1, "CAT"))
|> Enum.filter(&String.contains?(&1, "DOG"))
~~~

* still too verbose?

~~~
import String
import Enum

"words.txt"
|> File.stream!
|> map(&trim/1)
|> filter(&contains?(&1, "CAT"))
|> filter(&contains?(&1, "DOG"))
~~~

* `map` creates a new collection of the same shape as an existing collection

## Part 2: reduce

* How do we sum a list of numbers

~~~ elixir
iex> [1,2,3,4] |> Enum.reduce(fn (value, sum) -> value + sum end)
10
iex> [1,2,3,4] |> Enum.reduce(0, fn (value, sum) -> value + sum end)
10
iex> [1,2,3,4] |> Enum.reduce(1, fn (value, sum) -> value * sum end)
24
~~~

* annotate

~~~ elixir
iex> [5,2,8,1,9,3,5,8] |> Enum.reduce(0, fn (value, sum) -> max(value, sum) end)
9
iex> [5,2,8,1,9,3,5,8] |> Enum.reduce(0, &max/2)            
~~~

but

~~~ elixir
iex> [-3, -1, -2, ] |> Enum.reduce(0, &max/2)   
0
~~~

Use form that takes first element as initial accumulator

~~~ elixir
iex> [-3, -1, -2, ] |> Enum.reduce(&max/2)   
-1
~~~
                    
~~~ elixir
iex> [5,2,8,1,9,3,5,8] |> Enum.reduce(&+/2)                                  
41
iex> [5,2,8,1,9,3,5,8] |> Enum.reduce(&*/2) 
~~~



