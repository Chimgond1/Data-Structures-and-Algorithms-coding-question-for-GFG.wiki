Welcome to the Data-Structures-and-Algorithms-coding-question-for-GFG wiki!


Professor and Parties::
QUESTION: A professor went to a party. Being an erudite person, he classified the party into two categories. He proposed that if all the persons in the party are wearing different colored robes, then that is a girl’s only party. If we even get one duplicate color, it must be a boy’s party. The colors of the robes are represented by positive integers.








class Solution {

    public static String PartyType( long a[], int n)
    {
#BRUTE FORCE APPROACH
#IT TAKE TIME COMPLEXITY OF O(N*N) and
# IT TAKE SPACE  O(1)
        // Your code goes here
        // for(int i=0;i<n;i++){
        //     for(int j=i+1;j<n;j++){
        //         if(a[i]==a[j]){
        //             return "BOYS";
        //         }
        //     }
        // }
        // return "GIRLS";
        
#OPTIMIZE APPROACH 

#IT TAKE TIME COMPLEXITY OF O(N*N) and
# IN WORST CASE O(N) OR IN BEST CASE OR IT TAKE SPACE  O(1)

         //create a object of hashmap
         HashMap<Long,Integer> hm=new HashMap<Long,Integer>();
        
        for(int i=0;i<n;i++){
            //if hashmap contain the element what we are traversing from array means return BOYS
            if(hm.containsKey(a[i])){
                return "BOYS";
            }
               //if hashmap not contain the element means add element into hashmap
             else{
            hm.put(a[i],1);
            }
        }
       return "GIRLS";
        
# ANOTHER OPTIMIZE APPROACH 

#IT TAKE TIME COMPLEXITY OF O(N*N) and
# IN WORST CASE O(N) OR IN BEST CASE OR IT TAKE SPACE  O(1)
          //create a object of hashset
          HashSet<Long> hs=new HashSet<Long>();
         for(int i=0;i<n;i++){
//if hashset contain the element what we are traversing from array means return BOYS
             if(hs.contains(a[i])) {
            	 return "BOYS";
             }
  //if hashset not contain the element means add element into hashset
              else{
                 hs.add(a[i]);
             }
         }
         return "GIRLS";
    }
}