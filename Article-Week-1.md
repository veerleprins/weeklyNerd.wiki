<!-- Progressive enhancement -->

## What do cake and code have in common?

<!-- Introduction -->

Just imagine: You are abroad and trying to find a good restaurant nearby. Since there is no WiFi available, you use your own internet connection to look for a suitable website. When you have seen a good site, of course you try to open it. The point is: Because you're abroad, you have a bad internet connection so the JavaScript and CSS files can't be loaded. This will only show you the HTML page. The whole site has become unusable. Frustrated, you close the site and then walk around the old-fashioned way, hoping to find a good restaurant.

This is a good example of why it is very important for developers to ensure that websites can be viewed everywhere. But how can you as a developer ensure this? This can be done by building the website in a progressive enhancement way. Progress... What? Yes, progressive enhancement.

<!-- What is it -->

### What is Progressive Enhancement (PE)?

Now, of course, the big question is: What is progressive enhancement? Just to clarify: It's not some kind of library or package that you can just install in your project. Progressive enhancement is actually:

> An approach to ensure that the basic functionality is accessible to everyone and everywhere but where the experience improves layer by layer.

In other words, with progressive enhancement it is important that the basic functionality must be able to work everywhere, even if you are abroad and trying to find the best restaurant around.

Personally, I always thought that progressive enhancement was purely a way of 'HTML first, then the CSS layer and then the JavaScript layer'. Still, progressive enhancement is slightly more complicated. A good way to explain what progressive enhancement is, is using 'Aarron Walter's hierarchy of user needs' with a cake metaphor. Since I love cake and everyone has eaten a piece of cake at some point, I think this is a very good metaphor to use.

#### Functional

The first layer that Aarron Walter named is the functional layer. In this layer it is important that the minimum functionality must work properly. In the case of the cake, it is important that the basic function for which the cake is made must be able to be performed: _eating the cake_. It doesn't taste like the best cake out there and you won't have the best experience eating this cake (because of the dryness and how it looks), but eating (the basic function) is possible.

#### Reliable

The second layer is the reliable layer. In this layer it is important that no matter how many times you repeat the base layer, it should always stay the same and the functionality should always be accessible. In the case of the cake, this relates to the ingredients and quantities: Even if you used the same ingredients 100 times with exactly the same conditions, the exact same cake should always be created. However, the cake still remains a bit dry, which means that the experience of eating a cake is not optimal.

#### Usable

The third layer is the usable layer, in which the experience for the user has already been greatly improved. Instead of being able to execute the basic function, the basic function can now be executed in an easier way. In the case of the cake, a layer of icing has now been added. This makes the cake easier to eat and therefore the experience of eating a cake will improve.

#### Pleasurable

The last layer is the pleasurable layer. Everything comes together in this layer: This is the ultimate user experience. In the case of the cake, this means that a tasty sauce and candles have been added. This ensures that someone actually enjoys eating the cake and will remember it, in other words the ultimate user experience.

#### So...

The most important of all these layers is _if one layer fails, a person can still achieve the goal he is trying to achieve._ This is exactly the idea with progressive enhancement, whether it's about eating a piece of cake or about websites:

> The user's goal should always be achievable but will improve the more he has at his disposal.

### How can you use this in code?

It is now of course important to know how you can use this in your website or application. What is important is to think carefully about the different layers with the most important: What is the main function of my app that should be accessible to everyone with the least possible presence? This can be, for example, filling in a specific form. Then it is also important to use feature detection: Constantly checking / using a fallback whether the user has a feature available / has this feature turned on. Because: not everyone uses a browser that has the latest technologies, not everyone uses the same browser / the same mobile and not everyone has every feature turned on. For example, a fallback can be done by using the following in CSS:

```CSS
article {
  display: flex;
  display: grid;
}
```

And the following in JavaScript:

```javascript
if (window.sessionStorage) {
  // Code for sessionStorage here
} else {
  console.log("Your browser is outdated OR you have your cookies turned off.");
}
```

In addition, it is very important to constantly check the website '[CanIUse.com](caniuse.com)' to check whether a certain piece of code that you want to use is also accessible to many people.

### Conclusion

So, progressive enhancement is a way to build your code in such a way that every user, wherever and in whatever circumstances, can use your website or application. It is therefore important that you start with the purpose of your application or website and improve the experience layer by layer. In code it is important to write fallbacks for this or to check whether this feature is present / enabled.
