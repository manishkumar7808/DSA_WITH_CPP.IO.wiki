//                            ************** if  and if else  condition**************

// to check the positive or negative number?

#include <iostream>
using namespace std;
  
  int main(){
  	
  	int a;
  	cin>>a;
  	
  	// if a is positive 
  	if(a>0){
	  
  	cout <<"a is positive"<< endl;
  
}
else{
	

  	cout<<"a is negative "<< endl;
  }

}

//output
4
a is positive
-5
a is negative



// ******to find the greater number between two numbers?******

#include<iostream>
using namespace std;

int main(){
	
	int a,b ;
	
	cout <<"enter the value of a "<<endl;
	cin>>a;
	cout<<"enter the value of b"<< endl;
	cin>>b;
	if (a>b) {
		cout<<"a is greater  "<<endl;
		
	}
	if (b>a) {\
	cout<<"b is greater " << endl;
	}
	
	
}

//output
enter the value of a
5
enter the value of b
7
b is greater


// ********to find the value a<b,a>b,and a is 0 ?********

#include <iostream>

using namespace std;

int main(){ 
	
	int a;
	
	cout<<" enter the value of a "<<endl;
	cin>>a;
	
	if (a>0) {
	cout<<"a is positive";
	}
	else
	{
		if(a<0) { 
		cout<<"a is negative";
		}
		else
		{
			cout<<" a is 0";
		}
	}
}

// output
 enter the value of a
5
a is positive

 enter the value of a
-5
a is negative

 enter the value of a
0
 a is 0



   //                         ****************** LOOPING ******************

   // 1.    ******WHILE LOOP ******
   
   #include <iostream>
   using namespace std;
   
   int main(){
   	
   	int n;
   	cin>>n;
   	
   	int i = 1;
   	
   	while (i<=n) {
   		cout<<i<<" ";
   		i= i+1;
	   }
   	
   }
   
//output

6
1 2 3 4 5 6

q ki maine condition i<=n liya hu isliye.

20
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20
q ki maine condition i<=n liya hu isliye.


// **********sum of total 100 numbers?**********

#include <iostream>
using namespace std;

int main(){
	
	int n;
	cin>>n;
	
	int i=1;
	int sum = 0;
	
	while(i<=n) {
		sum = sum +i;
		i = i + 1;
	}
	cout<<"value of sum is "<<sum << endl;
	
}
//output

100
value of sum is 5050

// formula for sum of value
// sum =n/2*(a+l)



// **********first star pattern question.**********

#include<iostream>
using namespace std;

int main(){
	
	 int n;
	 cin>>n;
	 
	 int i = 1;
	 
	 while(i<=n) {
	 	
	 	int j= 1;
	 	while(j<=n) {
	 	    cout<<"*";
	 	    j = j +1;
	 		
		 }
		 cout<<endl;
		 
		 i = i+1;
	 }
}
//output

5    // ye maine input liya
*****
*****
*****
*****
*****
