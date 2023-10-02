//                                          ************ RECURSION   (DAY 1)************

//    find a factorial in recursion

#include<iostream>
using namespace std;

int factorial(int n){
	// base case
	if(n== 0)
	return 1;
	
	int smallerproblem  =factorial(n-1);
	int biggerproblem= n*smallerproblem ;
	
	return biggerproblem;
	
}

int main(){
	cout<<"enter the number to find factorial"<< endl;
    int n;
	cin>>n;
	int ans = factorial(n);	
	cout<< ans << endl;
}

// output
enter the number to find factorial
5
120
enter the number to find factorial
4
24