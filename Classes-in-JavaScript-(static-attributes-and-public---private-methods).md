# Private and public methods

```javascript
var MyLearningClass = (function () {
    
        function MyLearningClass(_name) {
            this.name = _name;
        }
        
        // private method
        var printName = function (n) {
            console.log(n);
        };

        MyLearningClass.prototype.getMainAttribute = function () {
            printName(this.name); //Access to the static method
        };

       return MyLearningClass;
}());
```

You will get 

```javascript

var mlc1 = new MyLearningClass("one");
var mlc2 = new MyLearningClass("two");

mlc1.getMainAttribute();
mlc2.getMainAttribute();

// you will get

one 
two

```

# Be careful with Static attributes !!!

```javascript
var MyLearningClass = (function () {

    var staticName; // Common to every instances of new MyLearninClass

        function MyLearningClass(_name) {
            staticName = _name;
        }
        
        // private method
        var printName = function (n) {
            console.log(n);
        };

        MyLearningClass.prototype.getMainAttribute = function () {
            printName(staticName); //Access to the static method
        };

       return MyLearningClass;
}());

```
If you try the following

```javascript

var mlc1 = new MyLearningClass("one");
var mlc2 = new MyLearningClass("two");

mlc1.getMainAttribute();
mlc2.getMainAttribute();

// you will get

two 
two

```

# Export for nodejs / biojs

```javascript
if((module !== 'undefined') && (module.exports != 'undefined')){
    module.exports = MyLearningClass;
}

```