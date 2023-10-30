During the first class, we started with an introduction to the course. During this introduction, we received explanations about what we can expect from this course, what is expected of us, and all the other things you would typically expect in a first lesson.

In this class, we completed a brief survey with the goal of demonstrating how messy datasets often are. Everyone can interpret and respond to questions differently. This is especially true for open-ended questions where people can type their own text. Even for multiple-choice questions, data may need to be cleaned. How do you handle it when a user leaves a question blank or selects multiple answers?

## Exercises

To reimmerse ourselves in the world of coding, we kicked off the week with some coding exercises. These exercises involved cleaning up, converting, and ultimately displaying datasets. It began fairly simply, such as changing data types (`str` → `Number`). 

```js
let data = [1, 2, '3', '4', 5];

function convertArrayStringsToNumbers() {
	data = data.map((item) => Number(item));

	console.log(data);
}

convertArrayStringsToNumbers();
```

In later exercises, we, for instance, removed unnecessary data or converted all the first letters of names to uppercase.

```js
let data = ['robert', 'vincent', 'lAuRa', 'Cas', 'wIMER', 'rOOs'];

function convertArrayStringsToCapitalized() {
	data = data.map((item) => {
		return item.charAt(0).toUpperCase() + item.slice(1).toLowerCase();
	});

	console.log(data);
}

convertArrayStringsToCapitalized();
```

Later in the week, we did some other assignments. The goal of these exercises was to understand the basics of data cleaning using .map(), .filter(), .reduce() and forEach() loops.

I managed to go through these exercises quite quickly, mainly because I already have some experience in using these functions. All of the completed assignments can be found [here](https://github.com/ninadepina/tech-track-23-24/tree/main/week-1).

## Cleaning the survey

As mentioned before, we completed a brief survey in the first lesson to learn how messy datasets often are. Since I was done with this weeks exercises quite quickly, I was asked to start with cleaning the survey data. 

### Requirements
* convert titles that are sentences to one word
* convert titles to lower camel case (e.g. camelCase)
* dates need to always be formatted the same
* remove the 'Wat was je lievelingsdatum ook alweer?' question

I also chose to make names and sentences start with an uppercase letter, the rest of the answers start with a lowercase letter.

<table>

<tr>
<td> Before cleaning </td> 
<td> After cleaning </td>
</tr>

<tr>
<td>

```json
{
    "Timestamp": "10/16/2023 10:12:47",
    "Huisdier": "Hond",
    "OogKleur": "Blauw",
    "Windrichting": "Zuid",
    "Naam": "Nina",
    "Dag": "8/14/2001",
    "Wat was je lievelingsdatum ook alweer?": "14/08/2001",
    "Kleuren": "Zwart",
    "Unicorns": "Stomme beesten ze bestaan niet eens",
    "Zuivelproduct": "Kaas",
    "Later": "Gelukkig",
    "Wat wilde je later worden als je groot bent, maar nu toen je zelf 8 was?": "Stewardess",
    "ZinIn": "7",
    "Tosti": "Diagonaal"
}
```

</td>
<td>

```json
{
    "timestamp (dd/mm/yyyy hh/mm/ss)": "16/10/2023 10:12:47",
    "huisdier": "hond",
    "oogKleur": "blauw",
    "windrichting": "zuid",
    "naam": "Nina",
    "lievelingsdatum (dd/mm/yyyy)": "14/8/2001",
    "kleuren": "zwart",
    "unicorns": "Stomme beesten ze bestaan niet eens",
    "zuivelproduct": "kaas",
    "later": "gelukkig",
    "jeugdberoep": "stewardess",
    "zinIn": "7",
    "tosti": "diagonaal"
}
```

</td>
</tr>
</table>

The code I've written for cleaning this survey can be found [here](https://github.com/ninadepina/tech-track-23-24/blob/main/week-1/survey.js).

## Writing your own SVG

This week we've also learned the basics of an SVG and how to write one of your own. We got a link to a random emoji generator and we were challenged to recreate this emoji as an SVG. I recreated the 8ball emoji. My effort can be found [here](https://codepen.io/ninadepina/full/wvNwPme).