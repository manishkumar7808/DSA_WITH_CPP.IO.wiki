
//                                                    **************  4 PILLAR OF OOPS **************

//     ****1. ENCAPSULATION****


#include<iostream>
using namespace std;
\
// create a class 

class student {
	
	private:
		string name;
		int age;
		int height;
		
		 // function
		 
		 public:
		 	int getAge(){
		 		return this->age;
			 }
};

int main(){
	
	//create an object
	student first;
	
	cout<< "sb shi chal rha hai"<<endl;
	
	return 0;
}

///output
sb shi chal rha hai

//              **** 2. INHERITANCE****

#include<iostream>
using namespace std;

class human{
	public:
		int height;
		int weight;
		int age;
		
		public:
			int getAge(){
				return this->age;
			}
			void setWeight(int w){
				this->weight = w;
			}
};

class Male : public human{
	public:
		string color;
		
		void sleep(){
			cout<<"male sleeping"<<endl;
		}
};

int main(){
	Male object1;
	cout <<object1.age<< endl;
	cout <<object1.weight<< endl;
	cout <<object1.height<< endl;
	cout <<object1.color << endl;
	
	object1.setWeight(84);
	cout<< object1.weight << endl;
	
	// function ko bhi call kr dete hai 
	object1.sleep();
	
	return 0;
	
}

//output
4254537
0 weight 
1
// these all are gabage value because hmne koi bhi value put nhi ki
84// weight after put value

male sleeping //function

//              ******TYPES OF INHERITANCE******

////1.** SINGLE INHRITANCE

#include<iostream>
using namespace std;

class animal{

 public:
 	int age;
 	int weight;
 	
 	public:
 		void speak(){
 			cout << "speaking"<< endl;
		 }
};
class dog : public animal{
	
};


int main(){
	
	dog d;
	d.speak();
	cout << d.age<< endl;
	
	
	return 0;
	
}
// output
speaking
0

//// 2.** MULTILEVEL INHERITANCE

#include<iostream>
using namespace std;

class animal{

 public:
 	int age;
 	int weight;
 	
 	public:
 		void speak(){
 			cout << "speaking"<< endl;
		 }
};
class dog : public animal{
	
};
class germanshephard : public dog{
};


int main(){
	 germanshephard g;
	 g.speak();

	
	
	return 0;
	
}
// output
speaking

////3.** MULTIPLE INHERITANCE


#include<iostream>
using namespace std;

class animal{

 public:
 	int age;
 	int weight;
 	
 	public:
 		void bark(){
 			cout << "barking"<< endl;
		 }
};

class human{
	public:
		string color;
		
		public:
			void speak(){
				cout<<"speaking"<< endl;
			}
};

//multiple inheritance
class hybrid: public animal,public human{
};


int main(){
	hybrid obj1;
	obj1.speak();
	obj1.bark();
	
	return 0;
	
}
// output
speaking
barking

// 4.** HIERACHICAL INHERITANCE

#include<iostream>
using namespace std;

//     hierarchial inheritance 
class A {
	public:
		void func1(){
			cout<<"inside function 1"<< endl;
			
		}
};

class B: public A{
	public :
		void func2(){
			cout << "inside function 2"<< endl;
     }	
};

class C: public A{
	public:
		void func3(){
			cout<<"inside function 3"<< endl;
		}
};
int main(){
  A object1;
  object1.func1();
  
  B object2;
  object2.func1();
  object2.func2();
  
  C object3;
  object3.func1();
  object3.func3();
  
  
  return 0;
}

// OUTPUT
// for class A
inside function 1

// for class B.q ki class B ka A se connection hai
inside function 1
inside function 2

// for class c. q ki class C ka A se connection hai B se nhi .
inside function 1
inside function 3

// *** INHERITANCE  AMBIGUITY


#include<iostream>
using namespace std;

class A{
	public:
		void func(){
			cout<<"i am manish kumar"<< endl;
			
		}
};
class B{
	public:
		void func(){
			cout<<" from begusarai bihar"<< endl;
			
		}
};
class C: public A,public B{
	
}; 
int  main(){
	C obj;
	// obj.func(); aise use krna wrong  hai
	obj .A ::func();
	obj .B ::func();
	
	
	return 0;
	
}
// output

i am manish kumar
from begusarai bihar


// 3. POLYMORPHISAM
//
//                         ** COMPILE TIME POLYMORPHISAM

//      ****1. FUNCTION OVERLOADING****

#include<iostream>
using namespace std;

class A{
	
	public:
	void sayHello(){
		cout << " Hello manish kumar"<< endl;
		
	}


void sayHello(string name){
	cout<<"Hello"<< name<<endl;
	
   }
};

int main(){
	A obj;
	obj.sayHello();
	
	return 0;
}

// output
 Hello manish kumar


//           ****2.OPERATOR OVERLOADING****

#include<iostream>
using namespace std;


class A{
	public:
	int a;
	int b;
		
	public:
	int add(){
	return a+b;
	}
			
	void operator + (A & obj){
				
	int value1 = this -> a;
	int value2 = obj.a;
    cout <<"output"<< value2- value1<< endl;
				
			}
};

int main(){
	A obj1,obj2;
	obj1.a=4;
	obj2.a=7;
	
	obj1+obj2;
	
	return 0;
}

//output
output 3

 
#include<iostream>
using namespace std;

class Animal {
	public:
		void speak (){
			cout << "speaking"<< endl;
		}
};

class dog: public Animal {
	
	public:
		void speak(){
			cout<<"barking"<< endl;
		}
};

int main(){
	
	dog obj;
	obj.speak();
	
	return 0;
}
// output
barking // dog ka speak function hai barking.
