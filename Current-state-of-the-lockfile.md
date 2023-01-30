## Current state
A maven build consists of multiple stages with different dependency states. The following diagram shows them.
Currently, we can lock all declared dependencies and/or all dependencies needed at runtime. 
We cannot lock all dependencies after the final jar is built, currently.
![image](https://user-images.githubusercontent.com/25300639/215464659-e2b93e66-5954-4257-b4ad-1ce74ae41459.png)
