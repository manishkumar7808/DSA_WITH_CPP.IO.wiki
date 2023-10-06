//                                            ********************OOPS  CONCEPTS OF C++********************

// CLASS AND OBJECT  DAY 1

#include<iostream>
using namespace std;

// CLASS

class hero {
	// properties
	
	int health;
	
};

int main (){
	// creation of object 
	
	hero h1;
	
	cout << " size : "<< sizeof (h1)<< endl;
	
	return 0;
}

//// output

 size : 4// ( because integer take 4 bytes)
 
 
 //                              
 //                             **************WHEN CLASS IS EMPTY  THAN THE SIZE OF CLASS IS :-**************
 
#include<iostream>
using namespace std;

class hero {
	// properties
	

	
};

int main (){
	// creation of object 
	
	hero h1;
	
	cout << " size : "<< sizeof (h1)<< endl;
	
	return 0;
}

// OUTPUT
 size : 1 //(EMPTY CLASS)
