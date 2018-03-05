function Tamogotchi(tamoName) {
    //Name = new Tamogotchi("Name");
    this.petName;
    this.initialFood = 60;
    this.metabolismRate = 1000;

    /*
        add an array of objects
        -20 items
        -each element of the array has the following
            -mood(angry, happy, sad, joke)
            -mood percentage
            -saying(a saying relating the the mood)
    */
    let Tamogotchi(moods) = [
      {mood:"happy", moodPercentage:100, saying:"I am so Happy!"},
      {mood:"grumpy", moodPercentage:40, saying:"GRRRRRR!"},
      {mood:"hangry", moodPercentage:80, saying:"I am so hungry and angry!! I am Hangry"},
      {mood:"sad", moodPercentage:50, saying:"I am so sad!"},
      {mood:"angry", moodPercentage:60, saying:"I am ANGRY!"},
      {mood:"joke", moodPercentage:90, saying:"Knock Knock?! Who's there? Phillip! Phillip Who? Phillip my glass please!!!"},
      {mood:"anotherJoke", moodPercentage:60, saying:"When is the best time to go to the dentist? Tooth Hurty!!"},
      {mood:"yetAnotherJoke", moodPercentage:4, saying:"What's the difference between a Hippo and a Zippo? One is really heavy and the other is a little lighter!!!"},
      {mood:"cranky", moodPercentage:14, saying:"I'm gonna smash your face - I'm so cranky!!'"},
      {mood:"depressed", moodPercentage:8, saying:"Sniff, Sniff... I am the Sad!"},
      {mood:"loving", moodPercentage:99 saying:"I love you so much!!"},
      {mood:"weird", moodPercentage:16, saying:"Wanna watch me pick my nose??"},
      {mood:"alone", moodPercentage:1, saying:"1 is the loneliest number that you'll ever know!!!"},
      {mood:"sleepy", moodPercentage:67, saying:"ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ!!!"},
      {mood:"jokeAgain", moodPercentage:90, saying:"How did the hipster burn his tongue? He drank his coffee before it was cool!!!"},
      {mood:"lameJoke", moodPercentage:50, saying:"Why can't you trust trees? Because they are so shady!!"},
      {mood:"grossJoke", moodPercentage:20, saying:"Have you ever watched the movie 'Constipated'?It hasn't come out yet."},
      {mood:"codeJoke", moodPercentage:100, saying:"What's the object-oriented way to make money? Inheritance!!"},
      {mood:"nerdJoke", moodPercentage:99, saying:"Why did the programmer quit his job? Because he didn't get arrays!!!!"},
      {mood:"kidJoke", moodPercentage:98, saying:"Why is Peter Pan always flying? He Neverlands!!!"}
    ]
  function getMood() {
    return 
  }
    /*
        an array of compliments
        -10 items
    */
    let Tamogotchi(compliments) = [
      {compliment:"nice", saying:"You look really pretty today!"},
      {compliment:"critical", saying:"Did you put any makeup on today?!"},
      {compliment:"mean", saying:"Eww, you look so gross!!"},
      {compliment:"moreMean", saying:"Oh god I'm gonna throw up!!!!"},
      {compliment:"veryNice", saying:"I'm getting lost in your eyes!!!"},
      {compliment:"flirty", saying:"If I could rearrange the alphabet, I'd put U and I together!"},
      {compliment:"moreFlirty", saying:"If you were a fruit, you'd be a FineApple!!"},
      {compliment:"tooFlirty", saying:"Is that a mirror in your pocket? Cause I can see myself in your pants!!!"},
      {compliment:"tired", saying:"Did you get any sleep? You look tired!"},
      {compliment:"old", saying:"Is that a wrinkle I see?????"}
    ]
    /*
        add an array of favourite foods(at least 10)
        each element of the array should have
        -food name
        -food value
        -chance of food poisoning
    */
    let Tamogotchi(favFoods) = [
      {foodName:"orange", foodValue:20, foodPoisoning:.2},
      {foodName:"potatoe", foodValue:40, foodPoisoning:.6},
      {foodName:"deadlyYogurt", foodValue:90, foodPoisoning:.9},
      {foodName:"pasta", foodValue:30, foodPoisoning:.5},
      {foodName:"paint", foodValue:10, foodPoisoning:.1},
      {foodName:"glue", foodValue:15, foodPoisoning:.1},
      {foodName:"macAndCheese", foodValue:20, foodPoisoning:.9},
      {foodName:"bacon", foodValue:25, foodPoisoning:.3},
      {foodName:"waffle", foodValue:20, foodPoisoning:.4},
      {foodName:"pizza", foodValue:80, foodPoisoning:.6}
    ]

    this.init = () => {
        this.petName = tamoName;
        console.log(`Hi!  I'm ${this.petName}`);
        this.hatch();
    }
    this.init();
}
Tamogotchi.prototype.resetFood = function(){
    this.food=this.initialFood;
}

Tamogotchi.prototype.hatch = function(){
    this.resetFood();
    this.startMetabolism();
}
Tamogotchi.prototype.die = function(){
    clearInterval(this.metabolism);
    console.log("I am dead!");
}
Tamogotchi.prototype.startMetabolism = function(){
    this.metabolism = setInterval(()=> {
        this.food -=1;
        console.log(`${this.food} until I starve`);
        if(this.food<=0){
            this.die();
        }
    },this.metabolismRate);
}
  //This sets parameters for lasagna
Tamogotchi.prototype.eatLasagna = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=20;
}
  //This sets parameters for Orange
Tamogotchi.prototype.eatOrange = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=20;
}
  //This sets parameters for Potatoe
Tamogotchi.prototype.eatPotatoe = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=40;
}
Tamogotchi.prototype.eatDeadlyYogurt = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=90;
}
  //This sets parameters for Pasta
Tamogotchi.prototype.eatPasta = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=30;
}
  //This sets parameters for Paint
Tamogotchi.prototype.eatPaint = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=10;
}
  //This sets parameters for Glue
Tamogotchi.prototype.eatGlue = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=15;
}
  //This sets parameters for Mac and Cheese
Tamogotchi.prototype.eatMacAndCheese = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=20;
}
  //This sets parameters for Bacon
Tamogotchi.prototype.eatBacon = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=25;
}
  //This sets parameters for Waffles
Tamogotchi.prototype.eatWaffle = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=20;
}
  //This sets parameters for Pizza
Tamogotchi.prototype.eatPizza = function() {
    console.log(`can I see the food? ${this.food}`);
    this.food +=80;
}
  //This is the coffee requirement - speeds up metabolism
Tamogotchi.prototype.drinkCoffee = function() {
    console.log("I had a coffee!");
    clearInterval(this.metabolism);
    this.metabolismRate = 200;
    this.startMetabolism();
}
  //This is the drink beer requirement - not sure if the low number slows down metabolism
Tamogotchi.prototype.drinkBeer = function() {
    console.log("I had a Beer!");
    clearInterval(thia.metabolism);
    this.metabolismRate = 20;
    this.startMetabolism();
}

//a drink coffee command that speeds up the metabolism of your pet

//a drink beer command that slows down the metabolism of your pet

/*
an eat food command that will select a random food that will
-check if the pet gets food poisoning
-add points to the pets food count if they don't get food poisoning
-remove points from the pets food count if they do get food poisoning
*/

// a command that takes in a mood and returns a phrase

/*
    a command that takes in your name and returns you a compliment structured using template
*/
