# Static attributes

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