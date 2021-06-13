## Why chemistry can be important when coding

If you haven't been coding for very long, you've probably run into repeating a lot of code. For example, think of creating a button. Especially with extremely many pages you sometimes have to create multiple buttons because each page contains several buttons. This can certainly be very time consuming and therefore it would be much easier if you could do this in a more central place. That's why I like to talk about a component based structure, especially Brad Frost's: The Atomic Web Design Methodology.

### What are components?

First of all, it is good to know what exactly a component is. According to Techopedia, a component is:

> A functionally independent part of any system. It performs some function and may require some input or produce some output.

### Atomic Web Design

Now that we know what components are, we can better understand what the Atomic Web Design methodology entails.

Atomic Web Design was conceived in 2013 by _Brad Frost_. At that time he was looking for an interface design system to be able to organize pages in a structural way. Like many, it is of course best to take inspiration from nature. That's how he ended up with atoms. For anyone who didn't take chemistry in high school, atoms are incredibly tiny particles that cannot be seen with the naked eye. Just think of iron (Fe) or calcium (Ca). When atoms are put together, they are called molecules. A very well-known molecule is water (H2O). When you then have a lot of molecules together again, you get an organism (a human, plant, etc.).

Enough about chemistry. The question now is: What do atoms and components have in common? Actually, this is very simple: just like components, atoms are a small part of the larger whole. This is exactly the thinking behind the atomic web design methodology.

#### Atoms

In Atomic Web Design you also start with atoms:

> These are the smallest parts of a page.

Just think of simple HTML parts such as a button, an input field and a title. On their own, these parts don't amount to much. Yet you can already see here that when you create an 'atom' and dynamically add text or styling, this is a reusable component.

#### Molecules

Then there are molecules.

> So, just like in nature, molecules are different atoms together.

An example of this could be an input field with a label and a button that serves as a search functionality. Or a title with several pieces of text that represents an article. So you see that molecules already have more of a purpose than atoms on their own.

#### Organisms

The following classification are, just like in nature, organisms.

> Organisms are made up of different molecules and/or atoms.

In code this could for example be a section on the page such as the header containing the navigation and a search functionality. Or a section with multiple articles and a title at the top that reads "Today's news."

#### Templates

Then you have templates, something that is no longer based on chemistry. Templates are relatively vaguer than discussed so far. The bottom line is this:

> Templates are page-level objects that place components on a layout and articulate the underlying content structure of the design.

So it is actually the layout that a page can contain. This does not necessarily have to represent a specific page.

#### Pages

Finally it's the turn of the pages. The pages contain specific examples of templates to show what that interface will look like (including the content).

### Why would you use Atomic Web Design

Now the big question is: Why would you want to use the Atomic Web Design methodology when coding? Of course I have found a number of reasons (both online and from my own experience) why you should start using this methodology as soon as possible:

#### 1. Don't Repeat Yourself (DRY)

First of all, classifying websites in this way makes you think about various separate parts that, among other things, return more often on the page. By making this as a separate atom, you ensure that you can make the code dynamic so that you do not have to repeat yourself 20 times but simply call that one component. Think about that button again. Instead of creating a button 10 times, you only need to create 1 button dynamically as an atom.

#### 2. Easy to maintain and update

Because you only have to create an atom once for a part that is often present on the page, it is also easier to change or remove it in one place on the page. You only have to look in the folder atoms and search for the specific atom.

#### 3. Not only usable with HTML files

The advantage of this methodology is that it doesn't have to be just about the HTML tag. It can also be a certain styling or interaction that comes back more often on the page. Think, for example, of a specific styling for a secondary button that appears more often on the page.

#### 4. Useful during teamwork

When you work in a team, it can sometimes be difficult to know exactly who is doing what and whether you are all on the same page. By first looking at the design together, dividing it into components, it is easier to make a division of tasks. One deals with these atoms and the other with making other atoms. Furthermore, this also teaches you to really make your code dynamic in a team.

#### 5. It is easier to change the layout

And last but not least: Because you are constantly mixing atoms and molecules, it is easier to see what really fits where on a page. You simply only need to place certain organisms elsewhere in the layout.

### Conclusion

So components are small pieces of code that are reusable and dynamic. By building components with thinking about chemistry in mind, you come a long way. The atomic web design methodology ensures that you do not have to repeat yourself, your websites are easier to maintain, it is more pleasant to work in a team and it is easier to adjust the layout. Still important sometimes, isn't it, that chemistry.

---

Sources that I've used:

- Helmenstine, A. M. (2019, 12 januari). Examples of Atoms. ThoughtCo. https://www.thoughtco.com/what-are-some-examples-of-atoms-603804
- Bray, R. (2019, 1 november). Atomic Design: 10 reasons you should be using it. Creative Bloq. https://www.creativebloq.com/web-design/10-reasons-you-should-be-using-atomic-design-61620771#:%7E:text=Code%20is%20more%20consistent&text=With%20Atomic%20Design%2C%20you%20use,likelihood%20of%20writing%20duplicate%20code.&text=Pattern%20Lab%20is%20a%20collection%20of%20tools%20that%20make%20Atomic%20Design%20easier.
- Techopedia. (2012, 20 november). Component. Techopedia.Com. https://www.techopedia.com/definition/3217/component
- Frost, B. (2013). Atomic Design Methodology. https://atomicdesign.bradfrost.com/
