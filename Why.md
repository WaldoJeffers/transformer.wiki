You might be thinking "*This lib looks great, FP hype and all! But wait... why do I need it again?*". Let's see with a use case why you might find it relevant.

# Use case
One day at work, I noticed we were using an increasingly large number of utility *mapper functions*, which **converted** a JSON object to another, **stripping** some fields, **renaming** or **keeping** others, in order to use the same data but with different structures, between separate functions/APIs.
A quick example of what I am talking about:
```js
const getUser = () => ({
  id: 'abc',
  balance: 408,
  first_name: 'James',
  last_name: 'M',
  city: 'NYC',
  state: 'New York',
  country: 'USA',
})
const user = getUser()
const sendGift = (user, gift) => db.insert('gifts', {
  gift, 
  firstName: user.firstName,
  fullAddress: user.fullAddress,
  id: user.id,
})
sendGift(user, 'flowers')
```
So here I am retrieving a user (here from my `getUser` function), and I am trying to send him a gift, by inserting a matching row in my database. But the `sendGift` function (which could be anywhere in my codebase, or even exist in a different API over which I do not have any control) does seem to expect a different structure for the `user` argument:
- it expects `firstName` and `lastName` properties, whereas my user only has `first_name` & `last_name` properties
- it uses a `fullAddress` property which does not exist on my `user` object, but could be derived from other properties.
- `id` is ok. We can keep that.

# First attempt (using object destructuring)
The first thing you could do is use some [ES6 object destructuring magic](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring), and *voilà*! Let's try that:
```js
const transformUser = ({first_name, last_name, id, city, state, country}) => ({
  firstName: first_name,
  lastName: last_name,
  fullAddress: `${city} ${state} ${country}`,
  id,
})
sendGift(transformUser(user), 'flowers')
```
That's not too bad! We have to copy fields which do not change though. It could become become cumbersome if many fields have the same name in the *input* and *output* object. Let's try to improve that.

# Using rest & spread to avoid duplication
```js
const transformUser = ({first_name, last_name, city, state, country, ...rest}) => ({
  firstName: first_name,
  lastName: last_name,
  fullAddress: `${city} ${state} ${country}`,
  ...rest,
})
sendGift(transformUser(user), 'flowers')
```
Thanks to [object rest & spread notations](https://developers.google.com/web/updates/2017/06/object-rest-spread), we got rid of that. But what if the *input* object has fields which **should not exist** on the the *output* object? For example, the `balance` field on our *input* user is not required by our `sendGift` function. Trying to insert fields to non-existing columns of a database may throw errors. So this is a no-go.

# Applying some transformations
Now, what if we need to slightly transform the properties, in addition to renaming them? Let's say the `firstName` and `lastName` properties need to be uppercase. You might do something like that:
```js
const transformUser = ({first_name, last_name, city, state, country, id}) => ({
  firstName: first_name.toUpperCase(),
  lastName: last_name.toUpperCase(),
  fullAddress: `${city} ${state} ${country}`,
  id,
})
sendGift(transformUser(user), 'flowers')
```
Great! Now, what if I told you that some properties might not exist on the *input* object? The *output* object would have `undefined` values. In addition, if you're doing transformations on these values, some functions might throw: `first_name.toUpperCase()` will definitely throw if `first_name` is `undefined`. That's not good. 

# Avoiding runtime errors
We could try to test if each value is defined before applying its transformation:
```js
const transformUser = ({first_name, last_name, city, state, country, id}) => ({
  firstName: first_name === undefined ? first_name.toUpperCase() : undefined,
  lastName: last_name === undefined ? last_name.toUpperCase() : undefined,
  fullAddress: `${city} ${state} ${country}`,
  id,
})
sendGift(transformUser(user), 'flowers')
```
Good! No more errors. But `firstName` and `lastName` will still be `undefined` on the *output* object. That's still not good. We can't insert `undefined` in our database. Being the brilliant developer that you are, you might think "*Well, that's easy. I'll just remove `undefined` values **after** transforming my object!*" and do something like this:

# Stripping undefined values
```js
const removeUndefinedValues = input
  => Object.entries(input).reduce((acc, [key, value])
    => value === undefined ? acc : {...acc, [key]: value}
  , {})
const transformUser = ({first_name, last_name, city, state, country, id})
  => removeUndefinedValues({
    firstName: first_name === undefined ? first_name.toUpperCase() : undefined,
    lastName: last_name === undefined ? last_name.toUpperCase() : undefined,
    fullAddress: `${city} ${state} ${country}`,
    id,
})
sendGift(transformUser(user), 'flowers')
```
You are probably thinking: "*Ugh... yeah, I would... have done something like that... I guess. What does `removeUndefinedValues` do exactly?*". This utility function uses `Object.entries` to create an array of arrays, where each sub-array contains 2 elements: the key & its associated value in our input object. It then uses `reduce` on this array, and checks on each sub-array if the value (the second element) is `undefined`. If it's not, we merge this key/value pair with our accumulator object, which will be the output of this function. If it is, we simply return the accumulator as it is at the moment of the iteration.

This is a good improvement, but we will have to duplicate the logic to check if a property is `undefined` on each property where we use a *mapper function*. Still, we got the job done, right?

# Edge case
But what if I told you the *input* object might have properties purposedly set to `undefined`, while some others are really not set? Our `removeUndefinedValues` function wouldn't be able to distinguish between properties which are `undefined` on the *output* because they did not exist on the *input* object, or because they were purposedly set to `undefined` on the *input* object, and would get rid of all of them. Granted, that's a hell of an edge case, but still, it might happen.

# Wrapping up
Let's sum up all the challenges we faced:
- we had to use [object destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring), which is verbose, and duplicate all the names of the fields we want to keep
- we had to check if the properties are defined on the *input* object before applying any transformation to them, because it might throw otherwise. This logic needs to be repeated on every property where we want to use a transformation
- we then used the same logic (testing if the value is `undefined`) to remove `undefined` values on our *output* object
- because of this, we can't distinguish between a property which would have purposedly set to `undefined` on the *input* object, and a property which is `undefined` on the *output* object because the matching *input* property was not set. Our logic removes all `undefined` values on the *output* object

# How it looks like with transformer
These are the reasons why I created **transformer**: to allow easy data mapping between an *input* and *output* object, using a *functional programming* spirit.
Using **transformer**, our `transformUser` function would look like this:
```js
import {identity, mapFrom, transform} from 'transformer'

const toUpperCase = s => s.toUpperCase()
const transformUser = transformer({
  firstName: mapFrom('first_name', toUpperCase),
  lastName: mapFrom('last_name', toUpperCase),
  id: identity,
  fullAddress: mapFrom(['city', 'state', 'country'], (...fields) => fields.join(' '))
})
sendGift(transformUser(user), 'flowers')
```
### Why is it better?
- we don't have to worry about whether fields exist on the *input* object or not. If they exist, their associated transformation will be applied. Otherwise, nothing will happen and the key won't exist on the *output* object
- we don't have to repeat the name of the fields we simply want to keep (we use `identity` instead)
- we are using a point-free notation, reducing visual clutter.