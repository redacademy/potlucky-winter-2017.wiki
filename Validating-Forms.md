# Gandalf Validating Forms
## Examples 
### Sign up form

```javascript 
import SignupForm from 'js/components/SignupForm 
   //in a react component 
<SignupForm/>
```


### Login Form
```javascript 
import LoginForm from 'js/components/LoginForm 
   //in a react component 

<LoginForm/>
```

### To build a generic form
```javascript 
class Generic extends Gandalf {
  constructor() {
    const fields = {
      name: {
        component: TextInput,
        validators: ['required'],
        errorPropName: 'error',
        onChangeHandler: 'onChangeText',
        props: {
          placeholder: '',
          style: styles.login
        },
        getValueInOnChange: (text) => text,
        debounce: 500,
      },
    };
    super(fields);
  }
  handleSubmit() {
    const data = this.getCleanFormData();
    if (!data) return;
    // Submit to REDUX here
    console.log('goin\' to REDUX', data);
    return data;
  }
  render() {
    const fields = this.state.fields;
    return (
      <View style={styles.mainContainer} >
        <View style={styles.container} >
          <View style={styles.container} >
            {fields.name.element}
          </View>
          <View style={styles.errorContainer} >
            <Text style={styles.errorMessage}>
              {fields.name.errorMessage && fields.name.errorMessage}
            </Text>
          </View>
        </View>
        <TouchableHighlight style={styles.button} onPress={() => this.handleSubmit()}>
          <Text style={styles.buttonText}>Login</Text>
        </TouchableHighlight>
      </View >
    );
  }
}
export default Generic;
```

## What is missing

Each Form's handleSubmit function is currently blank and will need to be wired up to redux.