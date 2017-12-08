So you might think "This lib looks great, FP hype and all! But why do I need it again?". Let's see some use cases where you might find it relevant.

# Some context
One day at work, I noticed we were using an increasingly large number of utility *mapper functions*, which **converted** a JSON object to another, **stripping** some fields, **renaming** or **keeping** others, in order to use the same data between separate APIs or functions having different data requirements.
A quick example of what I am talking about:
```js
const getUser = () => ({
  id: 'abc',
  balance: 408,
  first_name: 'James',
  last_name: 'M',
  city: 'NYC',
  state: 'New York',
  country: 'USA'
})
const user = getUser();
const sendGift = (user, gift) => db.insert('gifts', {
  gift, 
  firstName: user.firstName,
  fullAddress: user.fullAddress,
  id: user.id
})
send(user, 'flowers');
```
So I am getting a user (here from my `getUser` function), and I am trying to send him a gift, by inserting a matching row in my database. But the `sendGift` function (which could be anywhere in my codebase, or even exist in a different API over which I do not have any control) does seem to expect a different structure for the `user` argument:
- it expects `firstName` and `lastName` properties, whereas my user only has `first_name` & `last_name` properties
- it uses a `fullAddress` property which does not exist on my `user` object, but which could be derived from other properties.
But `id` is ok though, we can keep that.

The first thing you could do is use some ES6 object destructuring magic, and *voilà*! Let's try that:
```js
const transformUser = ({first_name, last_name, id, city, state, country}) => ({
  firstName: first_name,
  lastName: last_name,
  fullAddress: `${city} ${state} ${country}`,
  id,
})
sendGift(transformUser(user), 'flowers')
```
That's not too bad! We have to copy fields which do not change though. It could become become cumbersome if many fields have the same name in the *input* and *output* object. Let's try to improve that:
```js
const transformUser = ({first_name, last_name, city, state, country, ...rest}) => ({
  firstName: first_name,
  lastName: last_name,
  fullAddress: `${city} ${state} ${country}`,
  ...rest,
})
sendGift(transformUser(user), 'flowers')
```
Thanks to object rest & spread notations, we got rid of that. But what if the *input* object has fields which **should not exist** on the the *output* object? For example, the `balance` field on our *input* user is not required by our `sendGift` function. Trying to insert fields to non-existing columns of a database may throw errors. So this is a no-go.
Now what if need to slightly transform the values, in addition to renaming the properties? Let's say we need the `firstName` and `lastName` properties to be uppercase. You might do something like that:
```js
const transformUser = ({first_name, last_name, city, state, country, id}) => ({
  firstName: first_name.toUpperCase(),
  lastName: last_name.toUpperCase(),
  fullAddress: `${city} ${state} ${country}`,
  id,
})
sendGift(transformUser(user), 'flowers')
```
Great! Now, what if I told you that some properties might not exist on the *input* object? This *output* object would have `undefined` values. In addition, if you're doing transformations on the values, some functions might throw: `first_name.toUpperCase()` will definitely throw if `first_name` is `undefined`. That's not good. You could try to test if the value is defined before applying the transformation:
```js
const transformUser = ({first_name, last_name, city, state, country, id}) => ({
  firstName: first_name === undefined ? first_name.toUpperCase() : undefined,
  lastName: last_name === undefined ? last_name.toUpperCase() : undefined,
  fullAddress: `${city} ${state} ${country}`,
  id,
})
sendGift(transformUser(user), 'flowers')
```
Good! No more errors. But `firstName` and `lastName` will still be `undefined` on the output object. That's still no good. We can't insert `undefined` in our database. Full of resources, you might think "Well, that's easy. I'll just remove `undefined` values *after* transforming my object!" and do something like this:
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
You: "Ugh... yeah, I would... have done something like that... I guess. What does `removeUndefinedValues` do exactly?". This utility function uses `Object.entries` to create an array of arrays, each sub-array containing 2 elements: the key & its associated value in our input object. It then uses `reduce` on this array, and checks on each sub-array if the value (the second element) is `undefined`. If it's not, we merge this key/value pair with our accumulator object, which will be the output of this function. If it is, we simply return the accumulator as it is at this moment of the iteration.

This is a good first improvement, but will have to duplicate the logic to check if a property is `undefined` on each property where we use a *mapper function**. Sometimes, you might use mappers defined elsewhere in your codebase which do not handle the case where the input property is `undefined`. I had to debug a hard bug related to this once. My `transformUser` function looked something like this:
```js
const getTitle = gender => {
  switch(gender){
    case 'male':
      return 'M.'
    case 'female':
      return 'MRS.'
    default:
      return ''
  }
}
const transformUser = ({first_name, gender}) => ({
  firstName: first_name,
  title: getTitle(gender),
})
```
We had a form where a user would select its gender, which would then define the title we recorded in our database.
The first time `transformUser` was called with a defined `gender` property on the *input* object, it performed as intended, correctly setting the `title` field in our database. But on subsequent calls, the `gender` property was not given to `transformUser` because we did not have this information anymore. Because the `getTitle` mapper did not handle the case where its input was `undefined`, it simply returned an empty string `''`, which was inserted in our database, overriding our previously correct `title` field and resulting in data loss.

Ok, so we had to write some extra-code, and will have to repeat each property name we want to keep between the *input* and the *output* object, but we got the job done!
But what if I told you the *input* object might have properties purposedly set to `undefined`, while others are really not set? Our `removeUndefinedValues` function wouldn't be able to distinguish between properties which are `undefined` on the *output* because they did not exist on the *input* object, or because they were purposedly set to `undefined`, and would get rid of all of them. Granted, that's a hell of an edge case, but it might happen.

Well, all of these examples are the reason why I created **transformer**: to allow easy data mapping between an *input* and *output* object, using a *functional programming* spirit.
Using **transformer**, our `transformUser` function would look like this:
```js
const toUpperCase = s => s.toUpperCase()
const transformUser = transformer({
  firstName: mapFrom('first_name', toUpperCase),
  lastName: mapFrom('last_name', toUpperCase),
  id: identity,
  fullAddress: mapFrom(['city', 'state', 'country'], (...fields) => fields.join(' '))
})
sendGift(transformUser(user), 'flowers')
```
Why is it better?
- we don't have to worry about whether fields exist on the *input* object or not. If they exist, their associated transformation will be applied, otherwise, nothing will happen and the key won't exist on the *output* object
- we don't have to repeat the name of the fields we simply want to keep (we use `identity` instead)
- we are using a point-free notation, reducing visual clutter.