
                      // LECTURE 2
                      
   #	include <iostream>             
    using namespace std;
    
    int main(){
    	
    	cout<<"Enter the number of elements "<<endl;
    	int n;
    	cin>> n;
    	
    	int a[n];
    	// take input from user 
    	for(int i=0;i<n;i++){
    		cin>>a[i];
		}
		
		int sum=0;
		for( int i=0;i<n;i++){
			sum += a[i];
		}
		cout<<sum<<endl;
		
		return 0;
	}

//output

Enter the number of elements
8
1 2 3 45 6 78 2 3
140