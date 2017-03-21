# Email Api

## Initial steps.

1. Import sendEmail from './js/helpers/email.js'

2. Using the sendEmail function pass in an object following this shape

  ```javascript
  {
  data:{ 
    receiver: string // the email that will receive the email
    sender: string // the email that it will say it came from
    receiverFName: string // the name that will be addressed in the email
    senderFName: string // the name that will sign the email at the bottom
    description: string // the description of the potluck given at the end of the email
    }
  }
  ```

3. ???

4. Profit

## If extra work is needed.

* if the email html needs to be changed it will be found in './js/helper/emailtemplate.js'

* if the fetch request needs to changed it is with the './js/helpers/email.js'