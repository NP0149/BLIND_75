# Maximum Product sub array

[Problem Link](https://leetcode.com/problems/maximum-product-subarray/)

```
class Solution {
    public int maxProduct(int[] arr) {
        int pf=1;
        int sf=1;
        int n=arr.length;
        int ans=Integer.MIN_VALUE;
        for(int i=0;i<arr.length;i++){
            if(pf==0){
                pf=1;
            }
            if(sf==0){
                sf=1;
            }
            pf*=arr[i];
            sf*=arr[n-i-1];
        ans=Math.max(ans,Math.max(pf,sf));
        }
        return ans;
    }
}
```

# Complexity Analysis

Time:O(n)

Space:O(1)
