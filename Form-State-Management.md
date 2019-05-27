Form is hard, this is not a joke. 

If we create a form that simply accepts values and submit it, it is easily doable.

However, things quickly become really difficult when we want the natural feel of UI flow together with validation, both introduce a lot of states.

Below is my thinking process of how a perfect form should behave:

1. Before the user visits the input of the form, we should highlight the input box with error or success colors and icons, even though empty input is not a correct input. In this case, every field in the form is in a state known as `untouched`. 

2. Although this is very unlikely, we can, however, do first-time async validation behind the scene after the form is mounted, this allows us to give a false impression that the async validation is very fast. This is useful if the user focuses the field with initial random input(extremely rare case, but of course we can also do it if the initial value is empty) and leave it immediately (`touched`) without modifying it.

3. An ideal validation is not to validate when user clicks submit button but when user filling the field, which means we validate each field individually. We should only validate `required` fields, if we validate `optional` field, it may confuse the user and lead him to think that the `optional` field is `required`. In short, any field that you want to validate, make it `required`.

4. Validation involves two processes, sync (input format validation) and async (server validation), the async validation, should run only if sync validation is passed. the reason behind this is input format validation normally finish in an extremely short time and if it failed, it saves you from spending resource on the server side to validate it. Never run server validation in sync, the reason is obvious, it blocks our UI.

5. If the user clicks the submit button without visiting or partially visiting the fields, we should change the state of `touched` to true and display "the field cannot be empty" message. We also don't need to validate `touched` fields individually again because those already validate straight after user finish typing in such fields, but we need to validate them in a batch at backend because never trust your data source.

6. When the user focuses on the field for the first time and not typing anything, we shouldn't start any new validation (we also don't need to stop background validation in point 2). 

7. When the user typing in the field, the field state is `active` and should highlight it with active color (normally blue). We do not validate until the user stop typing for a certain amount of time (eg 500ms) or leave the field.
If the user leaves the field immediately after stop typing, put the field in `blur` state, de-highlight the field and immediately run the validation (do not wait for the 500ms)

8. The reason we do not validate on the user every keystroke is first: we shouldn't judge his input if he hasn't finished typing; second: if the validation is async validation, WE are sending too much validation request to our backend.

9. During validation, load a spinner if the validation process is an async process. When the validation end, if it has no error, then highlight it as a `success` (normally green) else highlight it as a `failed` (normally red) and display error messages as text (possibly under the input field). If there is more than one condition why it failed, display all the conditions, this gives the user a clear clue what is wrong. Only display main errors, do not display chained error. 

10. If the field was `active` and the user left the field, always highlight the field with `blur`(the default). Meanwhile, `success` and `failed` highlight should persist. 

11. In this state, the field is `dirty`(the form has value and the value is not the same with initial value). Whether the validation result is a `succeed` or `failed`, as long as the user continues typing or revisit and start typing in the same field again, highlight the field as `active` but keep the error texts if any.

12. The reason to keep the error even though it no longer `failed` and is now `active`, is to remind the user the reason he changing the field and guides him while he is inserting new input and also recall point 8, we shouldn't judge before the user finishes typing.

update: after repeatedly testing, I found that not showing error message while validating make the user feel much better, this is probably because errors message itself is a source of stress. If the user needs clues, he can always wait until validation end and while he is waiting, we can entertain him with spinner.

13. What if the validation process is sync and the user immediately blur out after correcting his mistake in point 12, should we keep the error message, wouldn't that confuse the user that his input is still wrong? The solution is quite easy since we already implement spinner for async validation in point, whether you keep or remove the error message is not important as the user know that it is still validating thus keeping the error message would be more convenient, at least the user knows what he did wrong for the last input

14. What action should we take if the user cleared the field (`dirty` is false)? There are two possibilities, first is we should de-highlighted `failed` or `success` since the value is now equal to the initial value and the field look like what it is initially; second is we do not de-highlight, the highlight remains as it is. I prefer the latter one because if we de-highlight, it may give the user a false impression that the field is not `required` and reduce user attention on this field.

15. After the user clicks submit, scroll up to the first `failed` field (or first validating field, whichever first) and focus on it with extra highlight. 

16. When we are running async validation (for example check if the user already exists) when the user just finishes typing but shortly after, before the validation end, the user enters new input again, we should cancel the previous request if the request hasn't resolved.


***

Practically speaking, it is cumbersome to implement 100% of the features we want.

Majority of the features is possible thanks to React Final Form but it is not without limitation and bug.

Example of limitation:
There is one feature which is especially problematic, that is to cancel the after-typing validation delay when blurred (the 500ms stuff). This is due to Final Form only validate when the user is modifying the input, not when the user blurs or focus the field.

Example of the bug:
https://github.com/final-form/final-form-focus/issues/8
This hinders the implementation of point 15.
Update: After corrected the implementation of Final Form, this is now do-able, although it still has some issue with google autofill.

Example of Complication:
It is possible to carry out point 16, but with so much stuff going around, it may introduce bugs and debugging difficulty. 

Currently, it is best that we implement not all but only up to 60% (this will be specified after the form is properly built) of the feature to reduce the complication and development time.