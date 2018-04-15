# Welcome to the Javascript-an-own-high-order-function- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>


[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-higher-order-functions-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-dictonary-object-and-hasOwnProperty-/wiki)
***

[Higher-order functions](https://github.com/Incrementis/Javascript-higher-order-functions-/wiki) in Javascript have their benefits and these are:


 `1.` Bugfixing gets easier, because of the distributed logic (e.g. focusing on callback functions to find the ERROR!).

 `2.` Optimizing efficiency is also easier to handle, because of the distributed logic.

 `3.` The abstract code style makes it easier to read.


Even though Javascript offers a lot of intern Higher-order functions, it could be useful to write an own one.

In order to recognize when it is reasonable to write one, the developer should look for common patterns in his/her code.
As an example, lets asume there are three functions which all in itself concatenate values from an array. And depending on the type of the values they are differently handled. In this case the common pattern is the concatenating feature. And the "_differently handled_" part could be the callback functions.

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-an-own-high-order-function-/blob/master/wiki_images/Figure1.jpg)

In the picture above there are three valuers which evaluate the value of the user Input as follows:
* "_Valuer 1_" values all numbers and trashes rest.  
* "_Valuer 2_" values all upper case characters and trashes rest.
* "_Valuer 3_" values all vowels and trashes rest.

 
The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
