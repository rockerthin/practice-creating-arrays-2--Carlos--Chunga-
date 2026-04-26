<script>

//1
let greetings = Array(7)
console.log(greetings);


let filledArray = greetings.fill("Hello"); 
console.log(filledArray );

//2
let arr = filledArray.fill("Hi", 2, 6);
console.log(arr);


//3 - Array with 5 slots, each assigned index * 10
let newArray = Array(5);
for (let i = 0; i < newArray.length; i++) {
 newArray[i] = i * 10;
}
console.log(newArray);



</script>
