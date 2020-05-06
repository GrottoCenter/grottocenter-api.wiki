# Introduction
If you want to help Grottocenter to be understandable all over the world, you are on the right place!
Grottocenter uses [Transifex](https://www.transifex.com/) for the translation process. 

# Pre-requisites

First, create a [Transifex](https://www.transifex.com/signup) account.
Then, you need to ask a Wikicaves administrator to add you to the [Grottocenter's Transifex](https://www.transifex.com/wikicaves/grottocenter/v3_localisation/).

# Non-developpers

## How to help to translate Grottocenter? 

Once you are registered to Grottocenter's Transifex (see [Pre-requisites section](#pre-requisites)), follow this link => [https://www.transifex.com/wikicaves/grottocenter/translate/#](https://www.transifex.com/wikicaves/grottocenter/translate/#).

You will be asked to choose a translation language. For your language, at the left, you will find all the english expressions used in Grottocenter. You can filter them (ex: display only the "not translated" ones). Click on an expression and, in the middle, you will be able to enter its translation.

## My translations are not visible on the Grottocenter website, why? 

The translations are pulled by the developers and put online from time to time. Be patient :wink: 


# Developers

## How do I add a translatable expression to Transifex?

Once you are registered to Grottocenter's Transifex (see [Pre-requisites section](#pre-requisites)), follow this link => [https://www.transifex.com/wikicaves/grottocenter/v3_localisation/](https://www.transifex.com/wikicaves/grottocenter/v3_localisation/). 

Click on **"English"** and **"Download the ressource"**. This is the list of all the translations available in Grottocenter, in English, in JSON format.

Add expressions at the end of the file (respect the JSON syntax!) with the key and the value being your expression in english.

Once you are done go back to [Grottocenter's Transifex Ressources](https://www.transifex.com/wikicaves/grottocenter/v3_localisation/). Click the **"Update source file"** button and upload your new JSON file. The website checks the validity of your JSON for you: if it's not correct, take a closer look to your additions and fix the syntax issues :wink: 

### Placeholders

Transifex allows placeholders in the expressions. This can help you if you want your expression to be dynamic.

Example: 

`"The distance between Paris and Tokyo is 9710 km."`

To make this expression translatable and dynamic, use the following syntax in the JSON file: 

`"The distance between {0} and {1} is {2} km."`

This way, your expression can be used with any cities and distance :confetti_ball: 

## How do I use Transifex in the application?

Grottocenter's React application has a custom helper to make translation really easy.

Import the **Translate** component on top of your file: 

```js
import Translate from 'components/common/Translate';
```

Surround your translatable expression with it:
```js
<h1>
    <Translate>My Title</Translate>
</h1>

<p>
    <Translate>This is a text that needs to be translated.</Translate>
</p>
```

### Placeholders

To use placeholders, follow this syntax:

```js
<Translate id="The distance between {0} and {1} is {2} km."
values={{
    0: city1,
    1: city2,
    2: distance
}}/>
```
With **city1**, **city2** and **distance** being some Component props for example.