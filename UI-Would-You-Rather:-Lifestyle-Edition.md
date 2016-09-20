##UI Would You Rather:Lifestyle Edition

![Cake ](C:\Users\SophiaQin\Documents\Mechatronics\EventProject)
![Morning Routine](http://imgur.com/X6h8msj)
![Music](http://imgur.com/a/7NT9e)
![Drinks](http://imgur.com/TSz0BCY)

This is my code for my custom UI Would You Rather: Lifestyle Edition. 

```javascript
'use strict';


var floor = Math.floor;
var stage = new Stage();
// variables for scenes
var openingScene,
oneButtonScene, oneButtonDescScene,
twoButtonScene, twoButtonDescScene,
threeButtonScene, fourButtonScene, fiveButtonScene, sixButtonScene, labelScene;

function preload() {
}


function setup() {
  resizeCanvas(windowWidth, windowHeight);

  initMenuVariables();
  var oneButtonName = ["Let's Go!"];
  var oneButtonAction = [button1Action];
  oneButtonScene = new ButtonsScene("Would You Rather: Lifestyle Edition", //title
                                      "Finding out all of your interests in one quiz!", // sub title
                                      oneButtonName, // button names
                                      oneButtonAction, // button actions
                                      null, // home button action
                                      null); // next button action
  stage.addScene('OneButtonScene', oneButtonScene);
  
  var twoButtonFoodActions = [vanillaAction, chocolateAction];
  var twoButtonName = ["Chocolate Cake", "Vanilla Cake"]
  oneButtonDescScene = new ButtonsScene("Food!",
                                          "Which would you rather eat?",
                                          twoButtonName,
                                          twoButtonFoodActions,
                                          homeAction,
                                          null);
  stage.addScene('OneButtonDescScene', oneButtonDescScene);
  
  var fourButtonMorningActions = [cerealAction, sleepingAction, swiftAction, tuneAction];
  var fourButtonName = ["Eating cereal while catching up on emails", "Sleeping as long as possible", "Shower, get dressed, and then breakfast", "Jamming to tunes"];
  twoButtonScene = new ButtonsScene("Morning Routine",
                                      "What's your typical morning routine?",
                                     fourButtonName,
                                     fourButtonMorningActions,
                                      homeAction,
                                      nextAction);
  stage.addScene("TwoButtonScene", twoButtonScene);
  
  var musicActions = [popAction, indieAction];
  var twoMusicButton = ["Pop", "Indie"]
  twoButtonDescScene = new ButtonsScene("Music!",
                                          "Why type of music do you listen to?",
                                          twoMusicButton,
                                          musicActions,
                                          null,
                                          nextAction);
  stage.addScene("TwoButtonDescScene", twoButtonDescScene);
  
  var button3Names = ["Boba!", "Soda", "Starbucks"];
  var drinkActions = [bobaAction, sodaAction, starbucksAction];
  threeButtonScene = new ButtonsScene("Drinks!",
                                        "What kind of drink do you like to drink?",
                                        button3Names,
                                        drinkActions,
                                        null,
                                        nextAction);
  stage.addScene("ThreeButtonScene", threeButtonScene);
  
  var button4Names = ["YES", "Maybe", "Definitely Not", "Button 4"];
  var button4Actions = [drinkActions, sodaAction, starbucksAction, fourButtonAction];
  fourButtonScene = new ButtonsScene("Four Button Scene",
                                      null,
                                      button4Names,
                                      button4Actions,
                                      null,
                                      nextAction);
  stage.addScene("FourButtonScene", fourButtonScene);

  var button5Names = ["YES", "Maybe", "Definitely Not", "Button 4", "Button 5"];
  var button5Actions = [drinkActions, sodaAction, starbucksAction, fourButtonAction, fiveButtonAction];
  fiveButtonScene = new ButtonsScene("Five Button Scene",
                                     null,
                                     button5Names,
                                     button5Actions,
                                     null,
                                     nextAction);
  stage.addScene("FiveButtonScene", fiveButtonScene);
  
  var button6Names = ["YES", "Maybe", "Definitely Not", "Button 4", "Button 5", "Button 6"];
  var button6Actions = [drinkActions, sodaAction, starbucksAction, fourButtonAction, fiveButtonAction, sixButtonAction];
  sixButtonScene = new ButtonsScene("Six Button Scene",
                                     null,
                                     button6Names,
                                     button6Actions,
                                     null,
                                     nextAction);
  stage.addScene("SixButtonScene", sixButtonScene);
  
  labelScene = new LabelScene("Try Again!", "Better luck next time", homeAction, nextAction);
  stage.addScene("LabelScene", labelScene);
  
 stage.transitionTo('OneButtonScene');
}

function draw() {
  stage.draw();
}

function homeAction(){
  stage.transitionTo('OneButtonScene');
  //    comm.pause();
}

function nextAction(){
  stage.transitionTo('OneButtonScene');
  //    comm.pause();
}

function button1Action()
{
  console.log("Button 1 pressed");
  stage.transitionTo('OneButtonDescScene');
}

function vanillaAction() {
	console.log("Vanilla Cake Button pressed");
	stage.transitionTo('TwoButtonScene')
}

function chocolateAction()
{
  console.log("Chocolate Cake Button pressed");
  stage.transitionTo('TwoButtonScene');
}

function cerealAction()
{
  console.log("Cereal Button pressed");
  stage.transitionTo('TwoButtonDescScene');
}

function sleepingAction()
{
  console.log("Sleeping Button pressed"); ////////////////////////////////////////////
  //  stage.transitionTo('OneButtonDescScene');
  stage.transitionTo('TwoButtonDescScene');
 }
 
function swiftAction()
  {
	console.log("Swift Button pressed");
	stage.transitionTo('TwoButtonDescScene');
  }
  
function tuneAction()
  {
    console.log("Tune Button pressed");
	stage.transitionTo('TwoButtonDescScene');
  }

function popAction()
{
  console.log("Pop Button pressed");
  stage.transitionTo('ThreeButtonScene');
}

function indieAction()
{
  console.log("Indie Button pressed");
  stage.transitionTo('ThreeButtonScene');
  //  stage.transitionTo('OneButtonDescScene');
}

function bobaAction()
{
  console.log("Boba Button pressed");
  stage.transitionTo('LabelScene');
}

function sodaAction()
{
  console.log("Soda Button pressed");
  stage.transitionTo('LabelScene');
}

function starbucksAction()
{
  console.log("Starbucks Button pressed")
  stage.transitionTo('FourButtonScene');
}

function fourButtonAction()
{
  console.log("4th Button Action pressed");
  stage.transitionTo('FiveButtonScene');
}

function fiveButtonAction()
{
  console.log("5th Button Action pressed");
  stage.transitionTo('SixButtonScene');
}

function sixButtonAction()
{
  console.log("6th Button Action pressed");
}

// all these are needed to handle touch/mouse events properly
window.touchStarted = stage.touchStarted.bind(stage);
window.touchMoved = stage.touchMoved.bind(stage);
window.touchEnded = stage.touchEnded.bind(stage);
window.mousePressed = stage.mousePressed.bind(stage);
window.mouseDragged = stage.mouseDragged.bind(stage);
window.mouseReleased = stage.mouseReleased.bind(stage);
```