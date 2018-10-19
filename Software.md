### Arduino 

Link : https://zestedesavoir.com/tutoriels/686/arduino-premiers-pas-en-informatique-embarquee/742_decouverte-de-larduino/3418_le-langage-arduino-12/#1-10788_la-syntaxe-du-langage

With Arduino, we must use a minimum code when creating a program. This code allows us to divide the program we are going to create into two large parts.

card initialization function

void setup()

{

    // Initialization content

}

// main function, it repeats (runs) over and over again

void loop()

{

    // content of your program

}

This setup() function is called only once when the program starts. This is why it is in this function that we will write the code that only needs to be executed once. This function is called: initialization function. We will find there the setting up of the different outputs and some other adjustments. It's a bit like the start-up check-up. 

card initialization function

void setup()

{
   
 // Initialization content we write the code inside

}

Once you have initialized the program, you must then create your "heart", in other words, the program itself.


// main function, it repeats (runs) over and over again

void loop()

{

    // content of your program

}

It is therefore in this loop() function that we will write the content of the program. It should be noted that this function is called permanently, i.e. it is executed once, then when its execution is finished, it is re-run and over and over again. We are talking about an infinite loop.


**The synthesis of the language**

Program structure :

Void setup(){ ...} void loop(){ ...}

Statements :

; {}
// /* */
#define #include

Control structures :

If, if...else, for, switch case, while, do...while, break, continue, return, goto

Control structures :

Func type (param type,...)

Data types :
 
Void, Boolean, char, unsigned char, byte, int, unsigned int, word, long, unsigned long, float, doucle, string (char[])

Contructor :  

[]

Variables : 

Local, global, static local, volatile, const, sizeof()

Operators : 

Arithmetic = + - * / * / %
Comparison == != <> >= <= <=
Boolean && ||| !
Bitwise &|^~~""
Pointer Access *& 
Compound == -- +=-+-+*=/=&=|=|=

**The development environment**

Check : check for errors in codes
Load : compile the code and load the program on the Arduino card 
New : create a new sketch 
Open : open one of the sketches already present
Save : save the sketch 


