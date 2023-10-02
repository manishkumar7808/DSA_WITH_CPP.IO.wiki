
//                                           ************REFERANCE VARIABLE************
 
#include<iostream>
using namespace std;

int main(){
	cout<<"To print the value of i"<< endl;
	int i = 5;
	
	// create a referaance variable
	
	int& j = i ;
	
	cout<<  i << endl;
	i++;
	cout<<  i << endl;
	j++;
	cout<< j << endl;
	
	
	return 0;	
}


//output

To print the value of i
5
6 //after i++
7 //after j++