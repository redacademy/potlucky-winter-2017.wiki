# Form

##To Use
import Form from 'folder'
and in a render method <Form/>

Example:
```javascript
import Form from './../../components/Form'
// React Component starts
  render(){
  <Form validators={['required', 'email']} />
}
// The rest of the react component

```

## Current Parameters


1. Validators

Expects an array of strings matching to those below
  * email 
  * password (only checks for min length of 6)
  * number
  * required
Example:
```javascript
  <Form validators={['required', 'email']} />
```
2. Placeholder

Expecting a string which will act as a placeholder for your input field
Example:
```javascript
  <Form placeholder={'Hello world'}/>
```

3. KeyboardType

Expecting a string which will decide what keyboard is shown to the user
Example:
```javascript
  <Form keyboardType={'email-address'}/>
```
Acceptable parameters are: 
+ default 
+ email-address 
+ numeric 
+ phone-pad 
+ ascii-capable 
+ numbers-and-punctuation 
+ url 
+ number-pad 
+ name-phone-pad 
+ decimal-pad 
+ twitter 
+ web-search