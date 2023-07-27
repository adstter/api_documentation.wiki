We can imagine the loop like an array of spaces that can belong to different brands, imagine the following array:

![image](https://github.com/adstter/api_documentation/assets/4163099/b784e6af-129f-4bba-af4f-365fc13334ce)

In the image we can visualize a loop of 40 seconds, with 4 spots of 10 seconds. When a brand buys an space within the loop, it will buy the time of reproduction of that space. 

A campaign represents the collections of ads that will be visualized within one space of the loop.

Now imagine that the following brands have reserved the following spaces in loop

![image](https://github.com/adstter/api_documentation/assets/4163099/acbb460e-9107-405a-b1cd-9f52835dd2b8)

And each one of them may have different version of the video that will be reproduced, for example Pepsi have 3 different videos, Bimbo has 2 different videos, Coca Cola have 1 video, Publimovil has 2 videos. 

The loop can be imagined like:
![image](https://github.com/adstter/api_documentation/assets/4163099/ddb903af-ae2f-4bea-a713-13e4d3817361)

The reproduction should be executed as:

* Loop 1: Pepsi Video 1 -> Bimbo Video 1 -> CC Video 1 -> PM Video 1
* Loop 2: Pepsi Video 2 -> Bimbo Video 2 -> CC Video 1 -> PM Video 2
* Loop 3: Pepsi Video 3 -> Bimbo Video 1 -> CC Video 1 -> PM Video 1
* Loop 4: Pepsi Video 1 -> Bimbo Video 2 -> CC Video 1 -> PM Video 2
* ...

In Adstter Platform each Ad has a property named positionInLoop, which is an integer that define the position that correspond to a given brand within the loop, all ads that has the same positionInLoop should be reproduced in the same space, the positionInLoop will be sorted in ascending manner, and the value may have spaces, for example the following positionInLoop are possible: 1 -> 2 -> 5 -> 8 




