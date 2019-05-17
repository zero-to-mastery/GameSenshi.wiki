Form is hard, this is not a joke. 

If we create a form that simply accepts values and submit it, it is easily doable.

However, things quickly become really difficult when we want the natural feel of UI flow together with validation, both introduce a lot of states.

Below is my thinking process of how a perfect form should behave, imagine a sign-up form with two fields: email and password.

1. Before the user visits the input of the form, we should not validate and highlight the input box with error or success colors and icons, even though empty input is not a correct input. In this case, every field in the form is in a state known as `untouched`.

2. An ideal validation is not to validate when user clicks submit button but when user filling the field, which means we validate each field individually. We should only validate `require` fields, if we validate `optional` field, it may confuse the user and lead him to think that the `optional` field is `required`. In short, any field that you want to validate, make it `required`.

3. Validation involves two processes, sync (input format validation) and async (server validation), the async validation, should run only if sync validation is passed. the reason behind this is input format validation normally finish in an extremely short time and if it fails, it saves you from spending resource on the server side to validate it. You can, however, make both validation async and chain it for more fluid UI flow (although the benefit is extremely insignificant, your code does look a little bit nicer). Never run server validation in sync, the reason is obvious, it blocks your UI.

4. If the user clicks the submit button without visiting or partially visiting the fields, we should change the state of `untouched` field to `touched` and display "the field cannot be empty" message. We also don't need to validate touched fields because those already validate straight after user finish typing in such fields.

5. When the user typing in the field, the field state is `active` and should highlight it with active color (normally blue). We do not validate until the user stop typing for a certain amount of time (eg 500ms) leave the field.
If the user leaves the field, this put the field in `blur` state de-highlight the field and immediately run the validation (do not wait for the 500ms)

6. The reason we do not validate on the user every keystroke is first: we shouldn't judge his input if he hasn't finished typing; second: if the validation is async validation, you are sending too much request.

7. During validation, load a spinner if the validation process is an async process. When the validation end, if it has no error, then highlight it as a `success` (normally green) else highlight it as a `fail` (normally read) and display error messages as text (possibly under the input field). If there is more than one condition why it failed, display all the conditions, this gives the user a clear clue what is wrong. Only display main errors, do not display chained error. 

8. If the field was `active` and the user left the field, always highlight the field with `blur`(the default). Meanwhile `success` and `failed` highlight should persist. 

9. In this state, the field is `dirty`(the form has value and the value is not the same with initial value). Whether the validation result is a `success` or `fails`, as long as the user continues typing or revisit and start typing in the same field again, highlight the field as `active` but keep the error texts if any. The reason to keep the error even though the no longer `failed` and is now `active`, is to remind the user that the reason he changes the field and guides him while he is inserting new input and also recall point 6, we shouldn't judge before the user finishes typing.

10. What action should we take if the user cleared the field (empty value)? In this case, the field is `clean` and you should remove `success` or `failed` highlight (the reasoning is similar to point 1). However if the user clicks submit, we should fail (the reasoning is similar to point 4).