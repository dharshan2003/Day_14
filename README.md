# Day_14
Q1: function checkOddEven(number) {
    if (number % 2 === 0) {
        console.log(number + " is even");
    } else {
        console.log(number + " is odd");
    }
}

// Example test cases
checkOddEven(55); // 55 is odd
checkOddEven(40); // 40 is even
checkOddEven(9);  // 9 is odd
checkOddEven(2);  // 2 is even

Q2:function repeatCharacter(character, count) {
    let result = "";
    for (let i = 0; i < count; i++) {
        result += character;
    }
    return result;
}

// Usage example (as seen in your template)
var output = repeatCharacter(character, count);
console.log(output);

Q3:function findMax(arr) {
    // Return the maximum value using Math.max and spread operator
    return Math.max(...arr);
}

// Example test
const numberArray = [2, 9, 5, 3, 7, 11];
const result = findMax(numberArray);

console.log("Array:", numberArray);
console.log("Maximum Value:", result);
