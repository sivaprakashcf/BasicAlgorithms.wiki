# Hashing for better performance

1. When you need to do the list iteration, 
   and if you are ok with using an additional space for creating a Hash Map,
   then you can consider inserting the entries as Keys into the Hash Map,
   so that map.containsKey(x), will internally using Hashing technique, search will be faster

**2. Two-pass Hash table technique**

   a. in first pass, you will add all the elements into the HashMap
   b. in second pass, you do the search - ie call map.containsKey(x)

<pre><code>
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        map.put(nums[i], i);
    }
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement) && map.get(complement) != i) {
            return new int[] { i, map.get(complement) };
        }
    }
    throw new IllegalArgumentException("No two sum solution");
}
</pre></code>

 
**3. One pass Hash table technique **

   a. you will add all the elements into the HashMap only if the condition is not met
   b. condition is checked with the elements already added into the Hash Map
   c. Once the condition is met - we are done with our algorithm, we can exit


<pre><code>
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] { map.get(complement), i };
        }
        map.put(nums[i], i);
    }
    throw new IllegalArgumentException("No two sum solution");
} 
</pre></code>


