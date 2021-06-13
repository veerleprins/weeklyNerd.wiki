## What do cake and code have in common?

Just imagine: You are abroad and trying to find a good restaurant nearby. Since there is no WiFi available, you use your own internet connection to look for a suitable website. When you have seen a good site, of course you try to open it. The point is: Because you're abroad, you have a bad internet connection so the JavaScript and CSS files can't be loaded. This will only show you the HTML page. The whole site has become unusable. Frustrated, you close the site and then walk around the old-fashioned way, hoping to find a good restaurant.

This is a good example of why it is very important for developers to ensure that websites can be viewed everywhere. But how can you as a developer ensure this? This can be done by building the website in a progressive enhancement way. Progress... What? Yes, progressive enhancement.

### What is Progressive Enhancement (PE)?

Now, of course, the big question is: What is progressive enhancement? Just to clarify: It's not some kind of library or package that you can just install in your project. Progressive enhancement is actually:

> An approach to ensure that the basic functionality is accessible to everyone and everywhere but where the experience improves layer by layer.

In other words, with progressive enhancement it is important that the basic functionality must be able to work everywhere, even if you are abroad and trying to find the best restaurant around.

Personally, I always thought that progressive enhancement was purely a way of 'HTML first, then the CSS layer and then the JavaScript layer'. Still, progressive enhancement is slightly more complicated. A good way to explain what progressive enhancement is, is using 'Aarron Walter's hierarchy of user needs' with a cake metaphor. Since I love cake and everyone has eaten a piece of cake at some point, I think this is a very good metaphor to use.

#### Functional

The first layer that Aarron Walter named is the functional layer. In this layer it is important that the minimum functionality must work properly. In the case of the cake, it is important that the basic function for which the cake is made must be able to be performed: _eating the cake_. It doesn't taste like the best cake out there and you won't have the best experience eating this cake (because of the dryness and how it looks), but eating (the basic function) is possible.

![basic-cake](https://user-images.githubusercontent.com/35265583/121821336-b513c880-cc98-11eb-9ec2-c561fd4422f7.png)

#### Reliable

The second layer is the reliable layer. In this layer it is important that no matter how many times you repeat the base layer, it should always stay the same and the functionality should always be accessible. In the case of the cake, this relates to the ingredients and quantities: Even if you used the same ingredients 100 times with exactly the same conditions, the exact same cake should always be created. However, the cake still remains a bit dry, which means that the experience of eating a cake is not optimal.

![basic-cake](https://user-images.githubusercontent.com/35265583/121821336-b513c880-cc98-11eb-9ec2-c561fd4422f7.png)![basic-cake](https://user-images.githubusercontent.com/35265583/121821336-b513c880-cc98-11eb-9ec2-c561fd4422f7.png)

#### Usable

The third layer is the usable layer, in which the experience for the user has already been greatly improved. Instead of being able to execute the basic function, the basic function can now be executed in an easier way. In the case of the cake, a layer of icing has now been added. This makes the cake easier to eat and therefore the experience of eating a cake will improve.

![usable-frosting](https://user-images.githubusercontent.com/35265583/121821334-b3e29b80-cc98-11eb-83c4-20474a26efcd.png)

#### Pleasurable

The last layer is the pleasurable layer. Everything comes together in this layer: This is the ultimate user experience. In the case of the cake, this means that a tasty sauce and candles have been added. This ensures that someone actually enjoys eating the cake and will remember it, in other words the ultimate user experience.

![candle-cake](https://user-images.githubusercontent.com/35265583/121821335-b47b3200-cc98-11eb-968e-4eccf8b4ada6.png)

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

### Why would you use it?

Actually, there are two clear reasons for this: improving accessibility and performance by thinking about and using progressive enhancement.

Accessibility is, of course, a matter of course. There are many people who access the internet with, for example, an outdated browser alone. One reason for this may be that people do not know how to update their browser (think of older people who are less technical), it is not possible to update a browser to a newer version (think of people abroad who do not have about the latest computers / telephones) or because they don't have time for this at the moment (busy business people who quickly search for something on the internet). By taking this into account in your code (feature detection) you ensure that more people can still use your website, even though they do not get to see certain beautiful experiences.

Performance is another reason why progressive enhancement is so important. Because more and more features are added and websites are becoming larger in size, this ensures a longer loading time of websites. By putting the content of the page (and therefore the goal) first, it is ensured that users can already start viewing the website while it is still being loaded.

### Conclusion

So, progressive enhancement is a way to build your code in such a way that every user, wherever and in whatever circumstances, can use your website or application. It is therefore important that you start with the purpose of your application or website and improve the experience layer by layer. In code it is important to write fallbacks for this or to check whether this feature is present / enabled.

---

Sources that I've used:

- Fessenden, T. (2017, 17 maart). A Theory of User Delight: Why Usability Is the Foundation for Delightful Experiences. Nielsen Norman Group. https://www.nngroup.com/articles/theory-user-delight/#:%7E:text=Much%20like%20Maslow’s%20hierarchy%2C%20Aarron,advanced%20needs%20can%20be%20addressed.&text=Only%20when%20a%20product%20is,enjoyable%20aspects%20of%20the%20experience.
- Pickering, H. (2021, 4 januari). Is Progressive Enhancement Dead Yet? [Video]. https://briefs.video/videos/is-progressive-enhancement-dead-yet/
- Abati, A. (2019, 11 oktober). A quick introduction to progressive enhancement. LogRocket Blog. https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/
