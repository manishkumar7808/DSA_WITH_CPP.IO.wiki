
//                                   **************RECURSION  DAY -4**************

// **********STRING BY RECURSION**********

#include<iostream>
using namespace std;
void reverse(string& str, int i, int j){
	
	cout<< " call received for"<< str<< endl;
	
	// base case
	if(i>j)
	   return ;
	   
	   swap(str[i],str[j]);
	   i++;
	   j--;
	   
	   // reccursive call
	   reverse(str, i , j);
}

int main(){
	
	string name ="a b c d e";
		cout<< endl;
	
	reverse(name,0,name.length()-1);
	cout<< endl;
	
	cout<< name<< endl;
	
	
	return 0;
	
	}

// output

 call received fora b c d e
 call received fore b c d a
 call received fore b c d a
 call received fore d c b a
 call received fore d c b a
 call received fore d c b a

e d c b a  // finally reverse letter of [a b c d e]



//    **************PALINDROME BY RECURSION**************

#	include<iostream>
using namespace std;

bool checkpalindrome(string str, int i, int j ){

// base case
if(i>j) 
return true;

if(str[i]!=str[j])
return false;

else{
	// recursive call
//	return checkpalindrome(str,i+1,j+1); // for string name = "abcde"
	return checkpalindrome(str,i+1,j-1);//  for string name = "abbccbba"
  }	
}

int main(){
	
	
	//string name = "abcde";
	string name = "abbccbba";
	cout << endl ;
	
	
	bool ispalindrome = checkpalindrome(name, 0, name.length()-1);\
	
	if(ispalindrome){
		cout<< "its a palindrome"<< endl;
	}
	else{
		cout<< " its not a palindrome "<< endl;
		
			return 0;
	
	}

}

// output
 its not a palindrome// because string is"abcde";
 its a palindrome // because string name = "abbccbba";
  // bookkooob // also a palidrome
  
  

//  **************CALCULATING POWER USING RECURSION**************

#include<iostream>
using namespace std;

int power(int a, int b){
	
	// base case
	if(b== 0)
	return 1;
	
	if(b == 1)
	return a;
	
	// recursive call
	
	int ans = power(a, b/2);
	
	//  if b is even
	if(b%2 == 0){
		return ans *ans;
	}
	else{
		// if b is odd
		return a *ans *ans;
	}
}
int main(){
	
	int a,b;
	cin>> a>> b;
	
	int ans = power(a,b);
	
	cout<< "answer is"<< ans<< endl;
	
	return 0;
}

// output
 2 10   // 2 ka power 10
answer is 1024

3 10   // 3 ka power 10
answer is 59049