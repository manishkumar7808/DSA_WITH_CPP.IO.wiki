//                               ************ TO CONVERT DECIMAL NUMBER TO BIINARY NUMBER .************


#include<iostream>
#include<math.h>
using namespace std;

int main() {
	int n;
	cout <<"Enter the number: ";
	cin >> n;
	
	int ans = 0;
	int i = 0;
	while (n != 0 ) {
		 
		 int bit = n & 1;
		 
		 ans = (bit * pow (10, i) ) + ans;
		 
		 n = n >> 1;
		 i++;
	}
	
	cout<<"Binary is : "<< ans << endl;
	
}

//output
Enter the number: 10
Binary is : 1010

Enter the number: 50
Binary is : 110010



//                                       **************** TO CONVERT BINARY NUMBER INTO DECIMAL NUMBER****************

#include<iostream>
#include<math.h>
using namespace std;


int main(){
	
	int n; 
	cout <<"Enter the binary: ";
	cin >>n; //input number
	
	int i= 0, 
	ans = 0;
	
	while(n != 0){
		
		int digit = n % 10;
		
		if (digit == 1 ){
			ans = ans + pow(2, i);
		}
		n= n/10;
		i++;
	}
	cout<<"Number is: "<< ans << endl;
} 

//output wrong bta rha hai

Enter the binary: 10101
Number is: 21

Enter the binary: 110101
Number is: 53

