
                    // LECTURE 1.
   QUESTION .1 HOW CAN INITIALISE OUR ARRAY?                 
                    
  /*#include <iostream>
  using namespace std;
  
  
  int main(){
  	int a[5]={1,2,3,4,5}; /// intialisation
  	cout<<a[0]<<" "<<a[1]<<" "<<a[2]<<" "<<a[3]<<" "<<a[4]<<" "<<
	  endl;
  	
  	//printing value
  	
  	return 0;
  }
//OUTPUT
1 2 3 4 5


// 2nd METHOD FOR PRINT THE VALUE OF ARRAY. 

 #include <iostream>
  using namespace std;
  
  
  int main(){
  	int a[100]={1,2,3,4,5}; /// intialisation
  	for(int i=0;i<5;i++){
  		cout<<a[i]<<" ";
	  }	
  	return 0;
  }
//OUTPUT
1 2 3 4 5


 /*when we want to print the total vaue of array =100 but we have 
  give only 5 value then we use the FOR LOOP for solve this type of 
  question 

// when we initialise array rest of the position become zero(0).

 #include <iostream>
  using namespace std;
  
  
  int main(){
  	int a[100]={1,2,3,4,5}; /// intialisation
  	for(int i=0;i<100;i++){
  		cout<<a[i]<<" ";
	  }	
  	return 0;
  }
// OUTPUT
1 2 3 4 5 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 
0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
0 0 0 0