This section goal is to present the library architecture behind the fact that it is MVP.

# Why this MVP Library ?

Many articles explain the purpose of the MVP architecture, its advantages ... and explain how you can implement it, with samples on github repositories. I will let you find out these articles.

This library was made to make it easy to use the MVP architecture with some features in mind :
* being able to cancel a started task
* being independent from the lifecycle (at least not having to always care about it)
* avoiding the null check when accessing the view such as

     if(getView() != null){
         getView().showResult(result);
     }

Ok