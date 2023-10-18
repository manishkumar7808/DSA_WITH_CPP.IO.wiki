
//                                 ************STACK************

#include<iostream>
#include<stack>
using namespace std;


	
	// implementation  of stack class
	class Stack {
		// properties
		public:
			int * arr;
			int top;
			int size;
			
			// behaviour
			Stack( int size){
				this -> size = size;
				arr = new int [size];
				top = -1;
			}
			
			void push (int element){
				if(size - top> 1){
					top++;
					arr[top]= element;
				}
				else{
					cout << "stack overflow"<< endl;
					
				}
			}
			
			void pop(){
				if(top >=0){
					top--;
				}
					else{
						cout <<"stack underflow"<< endl;
					}
				}
				
		    
			int peek(){
				if(top >=0 )
				return arr[top];
				else
               {
               	cout << " stack is Empty"<< endl;
               	return -1;
								 }  				
				}
			bool isEmpty(){
				if(top == -1){
					return true;
				}
				else{
					return false;
				  }
					
				}
				
			};
			
	 int main(){
	 	
	 	Stack st(5);
	 	
	 	st.push(22);
	 	st.push(43);
	 	st.push(44);
	 	st.push(45);
	 	st.push(46);
	 	// 5 size ke element me 6 element dal diye to 
	 	st.push(46);
	 	
	 	cout << st.peek() << endl;
	 	
	 	st.pop();
	   cout << st.peek() << endl;
	    
	   	st.pop();
	    cout << st.peek() << endl;
	    
	    
	    st.pop();
	 	cout << st.peek() << endl;
	 	
	 	st.pop();
	 	cout << st.peek() << endl;
	 	
	 	st.pop();
	 	cout << st.peek() << endl;
	 	
	 	st.pop();
	 	cout << st.peek() << endl;
	 	
	 	st.pop();
	 	cout << st.peek() << endl;
	 	
	 	// after pop of  22 element
	 	if( st.isEmpty()){
	 		cout << " stack is Empty mere dost"<< endl;
	 		
		 }
		 
		 else{
		 	cout<< " stack is not empty mere dost"<< endl;
		 }
	 	

	
	
		//     ******creation of stack******
	stack <int> s;
		
	// **push operation**

	s.push(2);
	s.push(3);
	s.push(4);
	s.push(5);
	
	// POP 
	s.pop();
	
	cout <<"printing top element" << s.top() << endl;
	
	if(s.empty()){
		cout<<" stack is empty"<< endl;
	}
	else{
		cout << " stack is not empty"<< endl;
	}
	cout<< " size of stack is "<< s.size()<< endl;
	
	return 0;
}
	
//output
printing top element 4
stack is not empty  // because stack me 2  present hai
size of stack is 3
 
// output of immplement stack class	

46   // push the element
45  // pop the element
44
43
22
	
//  22 ko  pop  karne ke baad mera stack empty btayega
	
 stack is Empty
-1
stack underflow
 stack is Empt
-1	
	
// 5 size ke element me 6 element dal diye to	
	stack overflow
