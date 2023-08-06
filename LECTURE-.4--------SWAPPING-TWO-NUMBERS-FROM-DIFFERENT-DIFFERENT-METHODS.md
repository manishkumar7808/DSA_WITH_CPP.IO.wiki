                        // LECTURE 4
                        
    // SWAPPING TWO NUMBERS IN ARRAY
                        
  #include<iostream>
    using namespace std;
	
	int main(){
		int a,b;
		cin>>a>>b;
		
		cout<<"before swapping"<<endl;
		cout<<"a = "<<a<<endl;
		cout<<"b = "<<b<<endl;
		
		int temp = a;
		a=b;
		b=temp;
		
			cout<<"afetr swapping"<<endl;
		cout<<"a = "<<a<<endl;
		cout<<"b = "<<b<<endl;
		
		return 0;
		
	}    
		   
	// output
	25 36
before swapping
a = 25
b = 36
afetr swapping
a = 36
b = 25 	            

************// BY USING JOUR(^) METHOD************

#include<iostream>
    using namespace std;
	
	int main(){
		int a,b;
		cin>>a>>b;
		
		cout<<"before swapping"<<endl;
		cout<<"a = "<<a<<endl;
		cout<<"b = "<<b<<endl;
		
	      a= a^b;
	      b= a^b;
	      a= a^b;
		
			cout<<"afetr swapping"<<endl;
		cout<<"a = "<<a<<endl;
		cout<<"b = "<<b<<endl;
		
		return 0;
	}

// output
5 7
before swapping
a = 5
b = 7
afetr swapping
a = 7
b = 5
	 

********// BY USING IN-BUILT FUNCTION [swap()].********

#include<iostream>
    using namespace std;
	
	int main(){
		int a,b;
		cin>>a>>b;
		
		cout<<"before swapping"<<endl;
		cout<<"a = "<<a<<endl;
		cout<<"b = "<<b<<endl;
		
		swap(a,b);// this is a  in-built function
		
			cout<<"afetr swapping"<<endl;
		cout<<"a = "<<a<<endl;
		cout<<"b = "<<b<<endl;
		
		return 0;
	}
//output
1 2
before swapping
a = 1
b = 2
afetr swapping
a = 2
b = 1*/