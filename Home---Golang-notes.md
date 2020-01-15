# Golang Notes

#### ⌨️ ([0:00:00](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=0s)) Introduction

- All variables defined at compile time and statically typed
- Fast compile times
- Garbage collection
- Built-in concurrency
- Builds into single standalone binary
- golang.org, golandbridge.org

func main() is always the entry point

#### ⌨️ ([0:16:57](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=1017s)) Setting Up a Development Environment 
Add to .bashrc
 export PATH=$PATH:/usr/local/go/bin
 export GOPATH=/home/hagoromo/go

> go run src/github.com/EeveesEyes/antilope-backend/Main.go //run temporarily
hello, world
~/go$ go build github.com/EeveesEyes/antilope-backend //build executable
~/go$ ./antilope-backend
hello, world
~/go$ go install github.com/EeveesEyes/antilope-backend //install as dependency

#### ⌨️ ([0:35:48](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=2148s)) Variables

##### Declaration
3 formats:

    var i int 
    i = 42    

value not present at declaration

    var i int = 27

Not enough information about value to specify type

    i := 42

Auto-detect type

Variables can be initialized in var. block:
     
    var {
        actorName string = "Elisabeth"
        age int = 27
    }
    func main() {...


#####  ReDeclaration Shadowing
Variable with the inner-most scope takes precedence -> shadowing

    var i int = 27  
    func main() {  
       fmt.Println(i)  
       var i int = 42  
       fmt.Println(i)  
	}
>27
42

unused variables are detected and error is thrown, variables must be used

#####  Visibility
lower case are scoped to the package
upper case variable names are exposed to the outside world
block-scoped visible inside function 

there is no private scope

#####  Naming Conventions
Pascal or camelCase
package level variable names should be as verbose as possible 
#####  Type Conversions
    var i int = 42
    var j float32
    j = float(i)

int converted into strings converts into ascii char in default  -> `strconv.Int()`

#### ⌨️ ([0:57:05](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=3425s)) Primitives 

##### Boolean 

    var l bool = true
    n := 1 == 1
    m := 1 == 2
> true, bool
> false, bool

Zero Value: false
##### Numeric
###### Ints:

    n := 42 // signed int
    m m uint16 = 42 // unsigned int
>int8, int16, int32, int64 uint8, 16 32 64
 
 Operators:

| + | - | * | / | % |
|-|-|-|-|-|

 logic:

 | & | \| | ^ |  &^ | 
 |-|-|-|-|

shifts:

 | << | >> |
 |-|-|

operations between two different int types doesnt work -> type conversion
 
###### Floats: 

    n := 3.14
    n = 13.7e72
    n = 2.1E14
 Operators: 

| + | - | * | / |
|-|-|-|-|

Numeric type zero Value: 0
###### Complex Numbers:

    var n complex64 = 1 + 2i
   >(1+2i)
   

    	var n complex128 = 1 + 2i
		fmt.Printf("%v, %T\n", real(n), real(n))
		fmt.Printf("%v, %T\n", imag(n), imag(n))
		n = complex(5,12)
>1, float32
>2, float32

 
 Operators:

| + | - | * | / |
|-|-|-|-| 
 
Zero Value: (0+0i)
###### String types

	s := "this is a string"
	fmt.Printf("%v, %T\n", s[2], s[2])
	fmt.Printf("%v, %T\n", s[2], s[2])
	fmt.Printf("%v, %T\n", s[2], s[2])

strings are aliases for bytes, gernerally immutable 
Operators: + concat
Convertable into slice of bytes:

   	s := "this is a"
	b := []byte(s)
>[116 104 105 115 32 105 115 32 97], []uint8

Runes:
UTF32 Character , initialized in single-quotes:

	r := 'a'
	fmt.Printf("%v, %T\n", r, r)
>97, int32

process: strings.Reader#ReadRune()

#### ⌨️ ([1:26:29](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=5189s)) Constants 

##### Naming Constants

    const myConst int = 42 // dont export ( MY_CONST is be exported ) 

- Constants have to be initialized at compile-time (functions are evaluated at runtime), Immutable
- Constants can be shadowed
- Arrays cannot be constant

##### Typed Constants
Operate with the same type
##### Untyped Constants
compiler can infer the type 

    const a = 42 // type int
    var b int16 = 27 // type int16
    fmt.Printf("%v, %T\n", a+b, a+b) // implicit conversion
   >69, int16

##### Enumerated Constants
 ######   constant block, iota:
 
    const (
		_ = iota 	// 0 is ignored
	    a = iota
	    b
	    c		// pattern is detected
    )
    func main() {
		fmt.Printf("%v\n", a)
		fmt.Printf("%v\n", b)
		fmt.Printf("%v\n", c)
	}
>1
>2
>3

- iota is scoped to a constant block

##### Enumeration Expressions
- iota operations are evaluated +-/* , bitwise and bitshifting operations


#### ⌨️ ([1:47:53](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=6473s)) Arrays and Slices 

##### Arrays
- Creation
	
		gradea := [3]int{97,85,93}	//fixed init
		gradeb := [...]int{97,85,93}	//inferred size
		gradec = [3]int						//zeroed out arrray
		len(gradec)								// == 3
		fmt.Printf("Grades: %v", grades)
Go accesses array elements really fast -> faster to use arrays
Arrays are not considered values (not pointing to the data) -> coping an array copies all values too.
		
		gradea := [3]int{97,85,93}
		gradeb := a		// Copy all values
		gradec := &a 	// Copy reference and prevent copy

##### Slices

		gradea := []int{97,85,93}// No length predefined makes it a slice
		cap(gradea)				 // Length of the underlaying array
Slices are reference types, other than arrays. Values are referenced and not copied.

		a := []int{1,2,3,4,5,6,7,8,9,10}
		b := a[:]	//slice all
		c := a[3:]	// [including:excluding]
		d := a[:6]
		e := a[3:7] 
The make Funktion:

		a := make([]int, 3, 100)	// make(type, length, capacity)
		fmt.Println(a)
		fmt.Println("Length: %v\n", len(a))
		fmt.Println("Capacity: %v\n", cap(a))
		a = append(a, 1)			// new underlying array
		fmt.Println(a)
		fmt.Println("Length: %v\n", len(a))
		fmt.Println("Capacity: %v\n", cap(a))
>[0 0 0]
[]
Length: 0
Capacity: 0
[1]
Length: 1
Capacity: 2

Appending copies data to new underlying array of bigger size. Copying large Slices is a huge performance hit -> use make to initialize bigger starting array

The spread operator:

		a := []int{}
		a = append(a, []int{1,2,3,4,5}...)
Stack Operation
- append()
- pop: `b := [:len(a)-1]`
- remove from middle:
		
		a := []int{1,2,3,4,5}
		b := append(a[:2],a[3:]...) // References old `		
		// a is now [1,2,4,5,5]
		// b is now [1,2,4,5]

#### ⌨️ ([2:17:20](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=8240s)) Maps and Structs 

##### Maps
		mapA := make(map[string]int)
		mapA = map[string]int{
			"US": 5678,
			"DE": 45678,
			"FR": 876543,
		}
		mapA["GB"] = 765
		delete(mapA, "DE")
		fmt.Println(mapA["DE"]) //returns 0
		pop, ok := mapA["PO"]
		// pop == 0
		// ok == false
		
- A slice is not a valid key, arrays are tho.
- The return order is not guaranteed.
- Maps are reference types, which modifies copied maps when a copy of it is modified
##### Structs
		
	type Doctor struct {
		number int
		actorName string
		companions []string
	}
	func main {
		aDoctor := Doctor{
			actorName: "Jon Pertwee",
			number: 3,
			companions: []string {
				"a",
				"b",
				"c"
			},
		}
	}
Naming Conventions: capital first letter makes it global
###### Anonymous Structs:

		aDoctor := struct{name string}{name: "John"}
Organize unstructured data like api calls.
Copying structs is copying values (like arrays), copy by reference is possible:

		aDoctor := struct{name string}{name: "John"}
		bDoctor := aDoctor
		bDoctor.name = "Doe" // aDoctor.name == "John"
		bDoctor := &aDoctor
		bDoctor.name = "Doe" // aDoctor.name == "Doe"
Inheritance:
Is not supported. But composition is:
Composition is achieved by embedding structs into other structs:

	type Animal struct {
		Name string
	}
	type Bird struct {
		Animal
		CanFly	bool
	}
	b:= Bird{
		Animal: Animal{Name: "Emu"},
		CanFly: false,
	}
Composition should not be used for inheritance, better use interfaces.
	
###### Tags
	import (
		// ...
		reflect
		)
	type Animal struct {
		Name string `required max:"100"`
	}
	func main() {
		t:= reflect.TypeOf(Animal{})
		field, _ := t.FieldByName("Name")
		fmt.Println(field.Tag)
	}
>required max:"100"`

- Access: only possible with reflection.
- Tags are meaningless to go itself, they have to validated by i.e. validation frameworks.
#### ⌨️ ([2:48:00](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=10080s)) If and Switch Statements 
-		if true {
			// do sth.
		} // curly braces are mandatory
-		mapA = map[string]int{
			"US": 5678,
			"DE": 45678,
			"FR": 876543,
		}
		if pop, ok := mapA["DE"]; ok {
			// do sth, use pop...
		} else if true {
			/....
		} else {
			/....
Operators: 

| < | > | <= | => | && | \|\| | == | != | !|
|-|-|-|-|-|-|-|-|-|


- lazy evaluation: && and || will exit early when one operand is 0 (&&)/1 (||)

##### Switch:
No default falling-though (implicit break). Instead use keyword `fallthrough`

		switch i:=2+3;i {	// i is a tag, which gets evaluated
			case 1,5:
				// do sth.
			case 2,3:	// Chaining of cases
				// do sth.
			default:
				// do default
		}
Tagless:
		
		i := 10
		switch {
			case i <= 10:
				// do sth. this gets executed
			case i <= 20:
				// do sth. this does not get executed
				fallthrough
			case i <= 30:
				// do sth. this does get executed when i<=20
			default:
				// do sth.
		}
Type switch:

		var i interface{} = 1
		switch i.(type) {
			case int:
			case float:
			//....
		}
Exit early: use keyword `break`

#### ⌨️ ([3:21:17](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=12077s)) Looping 

		for i := 0; i < 5; i++ { // start; end; increment
			// do sth
		}
With two values:
		
		for i, j := 0, 0; i<3; i,j = i+1, j+2 {	fmt.Println(i, j)}
>0 0
1 2
2 4

The increment operation is not an `expression`, it is not part of a statement, but rather a statement on its own.

 `i,j` are scoped to the for-loop
 
		 i := 0
		 for ; i<5; {
			 // i is 0
		 }
		 // access to i is possible here

while - loop:
leave with keyword `break`, skip rest of one iteration with keyword `continue`
	 
	i := 0
	for i<5 {
		// i is 0
		i++
		if i%2==0 {
			continue
		} else if i==5 {
			break
		} 
	}
Lable:

	Loop: 						// Lable
		for i := 0; i < 5; i++ {
			for j := 0; j < 5; j++ {
				if j == 3 {
					break Loop	// breaks out of both loops
				}
			}
		}
	}
For-range loop:
for Arrays, Slices, Maps, Strings,.... and Channels (discussed later)

	s := []int{1,2,3}
	for k,v := range s {
		fmt.Println(k,v)
	}
>0 1
1 2
2 3

infinite loop:
	
	for {  //do sth. & break inside  }

#### ⌨️ ([3:41:34](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=13294s)) Defer, Panic, and Recover 

##### Defer
execute passed functions right before function returned
deferred functions are executed in lifo

	func main() {
		fmt.Println("start")
		defer fmt.Println("middle")
		defer fmt.Println("middle2")
		fmt.Println("end")
	}
>start
end
middle2
middle

Defer close() of a resource:

	res, err := http.Get("http://www.google.com/robots.txt")  
	if err != nil {  
	   log.Fatal(err)  
	}  
	defer res.Body.Close()  
	robots, err := ioutil.ReadAll(res.Body)  
	if err != nil {  
	   log.Fatal(err)  
	}  
	fmt.Printf("%s", robots)
Arguments are taken at the time defer is called:

		a := "start"
		defer fmt.Println(a)
		a = "end"
>start

##### Panic
Normal errors like i.e. file opening errors don't throw exceptions, but error messages. Exceptions are considered as states where the normal program flow cannot continue
	
	a,b := 1, 0
	ans := a/b
	fmt.Println(ans)
>panic: runtime error: integer divide by zero

panic on purpose:

	fmt.Println("start")
	panic("Sth bad happend")
	fmt.Println("end")
>panic: Sth bad happend

Simple panic when port is blocked: 

		http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {  
			w.Write([]byte("Hello Go!"))  
		})  
	   err := http.ListenAndServe(":8080", nil)  
	   if err != nil {  
	      panic(err.Error())  
	   }  
on localhost:8080:
>Hello Go!

when run twice:
>panic: listen tcp :8080: bind: address already in use

Notice you have to panic yourself, go lets that decision to you.

##### Recover
Come back from panic
recover will return nil when the application is not panicking, but when the application is panicking it will return the error for the cause of the panic
Anonymous function used here (discussed later)

	func main() {
		fmt.Println("start")
		defer func() {
			if err := recover(); err != nil {
				log.Println("Error:", err)
			}
		}()		// anonymous function call
		panic("Sth bad happend")
		fmt.Println("end")
	}
>start 
>2009/11/10 23:00:00 Error: Sth bad happend

Function that recovers from panic and logs error:

	func main() {
		fmt.Println("start")
		panicker()
		fmt.Println("end")
	}
	func panicker() {
		fmt.Println("about to panic!")
		defer func() {
			if err := recover(); err != nil {
				log.Println("Error:", err)
				// you could rethrow a panic with panic(err)
			}
		}()
		panic("Sth bad happened")
		fmt.Println("done panicking") // this gets skipped
	}	
>start
>about to panic!
>2009/11/10 23:00:00 Error: Sth bad happened 
>end

#### ⌨️ ([4:03:57](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=14637s)) Pointers 

##### Creation 

	var a int = 42
	var b *int = &a	// declarring a pointer
	fmt.Println(a, b)
	*b = 12
	fmt.Println(a, *b)	// Dereferencing pointer
>42 0x40e020
>12 12

Go does not allow pointer arithmetic i.e. `&a+4`

##### The `new` function

	type myStruct struct{
		foo int
	}
	func main() {
		var ms *myStruct
		ms = new(myStruct)
		fmt.Println(ms)
	}

##### Using `nil`
Pointers which are not initialize will hold the value `nil`
Best practice is to check pointers for `nil`

	type myStruct struct{
		foo int
	}
	func main() {
		var ms *myStruct
		ms = new(myStruct)
		(*ms).foo = 42	// either, or:
		ms.foo = 42		// syntactic sugar, compiler "understands"
		fmt.Println(ms.foo)
	}
>42

##### Types with internal pointers
Slices, Maps

#### ⌨️ ([4:21:30](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=15690s)) Functions 

- start with `func` 
- PascalCase or camelCase like variables
- pass paremeters like:
	
		func aFunc(a int, b string) {
		}
- syntactic sugar:
		func aFunc(a int, b, c string) {
		}
- passing by value modifies parameter only in function scope
- passing pointer  modifies parameter outside function scope
- variadic parameters : wrap all parameters into slice:

		func main() {	
			sum("The sum is", 1,2,3,4,5,6)
		}
	    func sum(msg string, values ...int) {
			fmt.Println(values)
		 	result := 0
		 	for _, v := range values {
			    result += v
		    }
		    fmt.Println(msg, result)
	    }
	>[1 2 3 4 5 6]
	>The sum is 21
	
	The variadic has to be the last parameter!
- return results with `return`
		
		func getOne() int {		// return type
			return 1
		}
- returning pointers are promoted onto heap memory, which does not free the address after the function exits
- return variables *can* be named at the top:

		func a() (result int) {
			result = 2
			return
		}
- multiple return values are possible:
		
		func main() {
			d, err := divide(5.0, 0.0)
			if err != nil {
				fmt.Println(err)
				return
			}
			fmt.Println(d)
		}
		func divide(a, b float64) (float64, error) {
			if b == 0.0 {
				return 0.0, fmt.Errorf("Cannot divide by zero")
			}
			return a / b, nil
		}
	>	Cannot divide by zero
- functions can be passed around
		
		func main() {
			func() {		// anonymous function
				//do sth
			}()					// run function
			
			// or 
			divide := func(a,b float) {
				// divide sth
			}
			divide(a,b)
			
			//or
			var divide func(float64, float64) (float64, error)
			divide = func(a,b float) (float64, error) {
				// divide sth
			}
			divide(a,b)
		 }
- methods are functions which are executed in a known context:
				
		func main() {
			g := greeter{
				greeting: "hello",
				name:     "john",
			}
			g.greet()
		}

		type greeter struct {
			greeting string
			name     string
		}

		func (g greeter) greet() {
			fmt.Println(g.greeting, g.name)
		}
	>hello john
	
	methods are **able to access** data of a type but **not able to manipulate** data of the type. Objects are copied. You can access the object by reference: 
	
		func (g *greeter) greet() {
		}
#### ⌨️ ([4:57:59](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=17879s)) Interfaces 
Interfaces don't describe data, interfaces describe behavior

		func main() {
			var w Writer := ConsoleWriter{}
			w.Write([]byte("Hello Go!"))
		}
		
		type Writer interface {
			Writer([]byte) (int, error)
		}
		
		type ConsoleWriter struct{}
		
		func (cw ConsoleWriter) Write(data []byte) (int, error) {
			// implementation
		}

The struct `ConsoleWriter` implements the method signature `Write` described by the interface `Writer`.

Interfaces have not be implemented by a struct, any type you can add methods to can implement an interface.

Interfaces can be embedded into each other:
		
		type Writer interface {
			Writer([]byte) (int, error)
		}	
		type Closer interface {
			Close() error
		}
		type WriterCloser interface {
			Writer
			Closer
		}
		
Interface types can be converted into the type of the specific implementation or other interface:
		
		//get WriterCloser from function
		var wc WriterCloser = NewBufferedWriterCloser() 
		wc.Write([]byte("something")
		wc.Close()
		bwc, ok := wc.(*BufferedWriterCloser)
		if ok {
			fmt.Println(bwc)
		} else {
			fmt.Println("Conversion failed!"
		}
		
> &{0x1233653}  			// conversion worked
		
The empty interface can always be defined on the fly: 
		
		var a interface{} = SomeType()
This makes variable types possible, does it?

The method set for a pointer interface is the sum of all of the value receiver methods and all of the pointer receiver methods. This means:
When an interface is implemented, if a value type is used, the method that implement the interface have to all have value receivers. If the interface is implemented with a pointer, the receiver type is irrelevant:

MethodSet(ValueType) = Set(Methods with ValueReivers)
MethodSet(PointerType) = Set(Methods with ValueReivers) + Set(Methods with PointerReivers) 

##### Best Practices
- use many, small interfaces
	- examples: io.Writer, io.Reader, interface{}
- Don't export interfaces for types that will be consumed
- Do export interfaces for types that will be used by package
- Design functions and methods to receive interfaces whenever possible

#### ⌨️ ([5:33:57](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=20037s)) Goroutines 
Concurrent and parallel programming.
##### Creating goroutines
Green thread: abstraction of a thread, which is not a big low-level thread. Safes memory consumption and is high-level. Cheap to create and destroy and operates on small stacks. Easy to run up to 10k green threads

    func main() {
	    go sayHello() // spin green thread
    }
    func sayHello() {
	    fmt.Println("Hello")
    }
no output because the main thread ends right after spawning the sayHello thread.

    func main() {
	    var msg = "Hello"
	    go func() {
		    fmt.Println(msg)
	    }() // green threads can access the context
	    msg = "Goodbye"	// race condition
	    //...
    }
   >Goodbye

Generally not a good idea to access Variables outside the closure -> use pass by value or lock the variable (WaitGroups).

##### Synchronization
WaitGroups:
Wait for goroutines to complete
	
    var wg = sync.WaitGroup{}	// share this globally
    func main() {
	    var msg = "Hello"
	    wg.Add(1) 	// increment the number of threads the wait group is waiting for
	    go func() {
		    fmt.Println(msg)
		    wg.Done()	// decrement the wg counter
	    }()
	    msg = "Goodbye"
	    wg.Wait()	// wait there are 0 to wait for
	    //...
    }
    
Mutexes:
Go locks variables in order to prevent race conditions.

    var wg = sync.WaitGroup{}	// share this globally
    var counter = 0
    var m = sync.RWMutex{}		// all can read, one can write at a time. Writing locks for reading
    func main() {
	    runtime.GOMAXPROCS(100)	// limit number of threads spawned
	    for i := 0; i < 10; i++ {
		    wg.Add(2)
		    m.Rlock()		// Read lock; 
		    go sayHello()	// prints counter
		    m.Lock()		// Write lock the variable
	 	    go increment()	// increments counter
	    }
	    wg.Wait()
    }
    func sayHello() {
	    fmt.Printf("Hello #%v\n", counter)
	    m.RUnlock()
	    wg.Done()
    }
    func increment() {
	    counter++
	    m.Unlock()
	    wg.Done()
    }
    
lock before running - this breaks concurrency and variable access is basically single threaded. This is basically slower than using no go routines.

##### Parallelism
By default, Go will use CPU threads equal to available cores
Change with `runtime.GOMAXPROCS`
More threads can increase performance, but too many can slow it down.

##### Best Practices
- don't create goroutines in libraries
	- let consumer control concurrency
- When creating a goroutine, know how it will end
	- avoids subtle memory leaks
- Avoid/Check for race conditions at compile time
	-  `go run -race` tells you the go routines which are accessing the same variables at the same time

#### ⌨️ ([6:05:10](https://www.youtube.com/watch?v=YS4e4q9oBaU&t=21910s)) Channels
Synchronize data between goroutines
##### Channel basics
	
	var wg = sync.WaitGroup{}
	func main() {
		ch := make(chan int) // create a channel, restricted to  int
		wg.Add(2)
		go func() {	//receiving go routine
			i := <- ch // receive data
			fmt.Println(i)
			wg.Done()
		}()
		go func() {
			i := 42
			ch <- i // send data into channel, passes a copy
			i = 27
			wg.Done()
		}
		wg.Wait()
	}
>42

Multiple senders and receivers on one channel:
	
		func main() {
		ch := make(chan int) // only channel
		for j:=0; j<5; j++ {
			wg.Add(2)
			go func() {	//receiving go routine
				i := <- ch // receive data
				fmt.Println(i)
				wg.Done()
			}()
			go func() {
				ch <- 42 // send data into channel
				wg.Done()
			}
		wg.Wait()
	}
>42 x5

`ch <- 42` waits for space in the channel (unbuffered channel used here)
Channels block sender side till receiver is available.
Block receiver side till message is available.

##### Restricting data flow
Restrict channel data flow direction (send-/receive-only channel):
pass the channel per value.
	
	go func(ch <-chan int) { // ch can only receive in this context 
	}(ch)
	go func(ch chan<- int) { // ch can only send in this context 
	}(ch)

Bidirectional channels can be casted to single-direction channels. (Only Channels!)

##### Buffered channels

	ch := make(chan int, 50)	// make buffered channel
	go func(ch <-chan int) {  
		i := <-ch
		wg.Done()
	}(ch)
	go func(ch chan<- int) {  
		ch <- 42
		ch <- 27
		wg.Done()
	}(ch)

Buffered channels are intended to handle goroutines with different frequencies. I.e. one end is much quicker for a moment than the other.

Range over channel:
	
	go func(ch <-chan int) {
		// read as many messages from the channel as possible
		for i := range ch {
			fmt.Println(i)
		}
		wg.Done()
	}

There can be an infinite number of messages in a channel: deadlock -> you have to close the channel.
##### Closing Channels
	
	go func(ch chan<- int) {  
		ch <- 42
		ch <- 27
		close(ch)
		wg.Done()
	}(ch)

Never send a message into a closed channel -> panic is thrown
The sender can not detect if a channel is closed. Really mean to close a channel!

You can pull more than one parameter from a channel:
	
	go func(ch <-chan int) {
		for {
			// if channel is closed, ok is false:
			i, ok := <- ch; ok {
				fmt.Println(i)
			} else {
				break
			}
		}
		wg.Done()
	}

##### Select statements
Switch for channels.
Simple logger implementation: 

	const (
		logInfo = "INFO"
		logWarning = "WARNING"
		logError = "ERROR"
	)
	type logEntry struct {
		time time.Time
		severity string
		message string
	}
	var logCh = make(chan logEntry, 50)
	func main() {
		go logger()
		defer func() {	// close after main() is done
			close(logCh)
		}
		logCh <- logEntry{time.Now(), logInfo, "App staring"}
		logCH <- logEntry{time.Now(), logInfo, "App shutting down"}
		// main will shut down all open goroutines
	}
	func logger() {
		for entry := range logCh {
			fmt.Printf(entry)
		}
	}

With Select statement:

	const ( //...	)
	type logEntry struct { //...	}
	var logCh = make(chan logEntry, 50)
	var doneCh = make(chan struct{})
	func main() {
		go logger()
		logCh <- logEntry{time.Now(), logInfo, "App staring"}
		logCH <- logEntry{time.Now(), logInfo, "App shutting down"}
		// ... do sth
		doneCh <- struct{}{} // pass empty struct
	}
	func logger() {
		for {
			select {	// block until message is received
			case entry := <-logCh:
				fmt.Printf(entry)
			case <-doneCh:
				break
			//	default: possible but will turn this
			//  into a non-blocking select statement
			}	
		}
	}