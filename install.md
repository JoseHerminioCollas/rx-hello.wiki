## Install

* Clone the repo: git clone 

`git clone https://github.com/JoseHerminioCollas/rx-hello.git`

* cd into the folder created 

`cd rx-hello`

* Install the dependencies 

`npm install`

* Create a sym link to used to in order to enable absolute paths in `require()` expressions.

	For example, I want to write this:

	`goatstone/func-stream/number-yield`  

	On my Mac I can use this line

	`ln -s /Users/goat/projects/hellorx/src/goatstone /Users/goat/projects/hellorx/node_modules/goatstone`

* Run some code with

	`node src/goatstone/index.js`