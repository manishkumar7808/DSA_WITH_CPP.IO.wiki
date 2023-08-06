                       // LECTURE 3
   // TO FIND LARGEST AND SMALLEST ELEMENT IN ARRAY.
   
   #include<iostream>
   using namespace std;
   
   int main(){
   	
   	int n;
   	cin>>n;
   	int a[n];
   	for (int i=0;i<n;i++){
   		cin>>a[i];
	   }
	   
	   int largest = INT_MIN;
	   
	   for (int i=0;i<n;i++){
	   	if(a[i]> largest){
		   largest = a[i];
		    }
		     	
	
	   }
	   cout<<"largest value ="<<largest<<endl;

	   
    return 0;   
}                     
  
//output
5
 1 2 3 45 6
largest value =45