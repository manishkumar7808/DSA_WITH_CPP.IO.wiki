

// LECTURE 4.
//                       (BITWISE OPERATOR )
// *************OPERATOR

#include<iostream>
using namespace std;

int main(){
	
	int a = 4;
	int b = 6;
	
	cout<<"a&b"<<(a&b)<<endl;
	cout<<"a|b"<<(a|b)<<endl;
	cout<<"~b"<<(~b)<<endl;
	cout<<"a^b"<<(a^b)<<endl;
}

//output
a&b4
a|b6
~b-7
a^b2
   
  //******** LEFT AND RIGHT SHIFT IN BITWISE OPERATOR.
   
                //   concept
cout<<(17>>1)<<endl;// 17/2
cout<<(17>>2)<<endl;// 17/ 2*2
cout<<(19<<1)<<endl;// 19*2
cout<<(21<<2)<<endl;// 21*2*2
}
//output

8
4
38
84


// ******   INCREMENT AND DECREMENT OPERATOR

int i =7;

cout<< (++i) << endl; // ans =8
// because isme pehle i ke value ko badhaya .

cout<< (i++) << endl;//  ans = 8 , i= 9
// because isme pehle i ka value ko use kiye then i ke value ko increment kiya.
 

cout<< (i--) << endl;// ans = 9 , i=8
// because misme pehle wala value ko use kiya than decrement kiya.

cout<< (--i) << endl;// ans = 7 ,i= 7
// because isme pehle i ke value ko decrement kiya than use kiya .


}

// output
8
8
9
7


//  ********** FOR LOOP

#include<iostream>
using namespace std;
int main(){
	
	int n ;
	cout<<"enter the value of n" << endl;
	cin >> n;
	
	cout<<"printing count from 1 to n" << endl;
    int i=1;
	for(; ; ) {
		if(i<=n){
			i++;
		
			cout<< i << endl;
		}
		
	else{
		break;
	}
		
  }
}

// output
enter the value of n
5
printing count from 1 to n
2
3
4
5
6


// for loop me multiple value ko bhi print kra skte hai.

#include<iostream>
using namespace std;
int main(){
	
	int n ;
	cout<<"enter the value of n" << endl;
	
	
	cout<<"printing count from 1 to n" << endl;
for(int a = 0, b =1, c= 2; 1>=0 && b>=1 && c>=2;a--,b--,c--){
	cout<<a <<" "<< b << " "<< c << endl;
   }
}



// sum of the all the value of n ?

#include <iostream>
using namespace std;

int main(){
	int n ;
	cout<<"enter the value of n" << endl;
	cin>> n;
	
	int sum =0;
	for(int i=1; i<=n; i++){
	
	    sum +=i;
	 
	 }
	 cout<< sum << endl;
	 
}

// output
enter the value of n
100// take input

5050// total sum



//   find  total number of fibonacci series?

#include<iostream>
using namespace std;

int main(){
	
	int n = 10;
	
	int a = 0;
	int b = 1;
	cout<<a << " " <<b <<" ";
	for(int  i = 1; i<=n; i++){
		
		int nextNumber = a+b;
		cout<<nextNumber<<" ";
		
		a= b;
		b= nextNumber;
	}

}
//output
0 1 1 2 3 5 8 13 21 34 55 89
// this is the fibonacci series  of 10. 


// ************VARIABLE AND SCOPING

#include<iostream>
using namespace std;

int main(){
	int a = 3;
	cout<< a << endl;
	
	if(true) {
		int b = 5;
		cout << b <<endl;
	}
	int b =1;
	cout<< b << endl;
}

//output
3
5
1
