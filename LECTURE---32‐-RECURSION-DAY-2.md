            	              ******************RELATIVE FUNCTIONS IN RECURSION******************

#include<iostream>
using namespace std;  
	

int power(int n){
	
	// base case
	if(n == 0)
	
	return 1;
	// recursive relation
	
	int smallerproblem = power(n-1);
	int biggerproblem =2 * smallerproblem;
	
	return biggerproblem;
	
}

int main(){
	int n;
	cin>> n;
	
	int  ans = power(n);
		
	cout<< ans << endl;
	return 0;
	
}

// output
10
1024//mean 2^10= 1024

5
32// mean 2^5=32



                                                   ****************PRINT COUNTING IN RECURSION****************

#include<iostream>
using namespace std;
	
void print (int n){
	
	// base case
	
	i0){
		return ;
	}
	cout<< n << endl;

	
	print(n-1);
}

int main(){
	int n;
	cin>> n;
	cout<< endl;
	print(n);
	
	return 0;
}

//output
// enter the nummber
5    

5
4
3
2
1

// enter the number
10

10
9
8
7
6
5
4
3
2
1