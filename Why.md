So you might think "This lib looks great, FP hype and all! But why would I need it again?". Let's see some use cases where you might find it relevant.

# Some context
One day at work, I noticed we were using an increasingly number of utility *mapper functions*, which converted a JSON object to another, stripping some fields, renaming or keeping others, in order to use data between different APIs or functions having different data requirements.
A quick example of what I am talking about:
```js
const getUser = () => ({
  first_name: 'James',
  last_name: 'M',
  city: 'NYC',
  state: 'New York',
  country: 'USA'
})
const user = getUser();
const sendGift = (user, gift) => db.insert('gifts', ({gift, firstName: user.firstName, fullAddress: user.fullAddress})
send(user, 'flowers'); // ???
```
So I am getting a user (here from my `getUser` function), and I am trying to send him a gift, by inserting a matching row in my database. But the `sendGift` function (which could be anywhere in my codebase, or even exist in a different API over which I do not have any control) does seem to expect a different structure for the `user` argument:
- it expects `firstName` and `lastName` properties, whereas my user only has `first_name` & `last_name` properties
- it uses a `fullAddress` property which does not exist on my `user` object, but which could be derived from other properties.