
// **************to find largest word in  a sentence in array?**************

#include <iostream>
using namespace std;

int main()
{
	// largest word in a sentence
	
	int n;
	cin >> n;
	cin.ignore();
	char arr[n+1];
	
	cin.getline(arr,n);
	cin.ignore();
	
	int i=0;
	int currLen = 0,maxLen = 0;
	
	while(1)
	{
	     if(arr[i] == ' ' || arr[i] == ' \0')
		 {
		 	if(currLen > maxLen)   /// yaha error bta rha hai
		 	{
		 		maxLen = currLen;
		 		
			 }
			 currLen = 0;
			 }
			 currLen++;	
		if(arr[i] == '\0')
	     	break;
		
		i++;
		
	 } 
	 
	 cout << maxLen <<  endl;
	  
	 return 0;
}

//output

10
manish or kumar
6   // ye 6 isliye aaya q ki manish 6 letter ka hai aur yah longest word bhi hai
