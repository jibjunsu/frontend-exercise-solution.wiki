## Getting started :flags:

#### Let's start your new workspace on [Gitpod](https://gitpod.io/workspaces/) with the following options:  
* **Context URL**, paste it with this:
```
https://github.com/jibjunsu/frontend-exercise/tree/main
```
* **Editor and Class**, keep it set to default.
<img src="https://user-images.githubusercontent.com/8939566/218148407-2d9d5e4c-e13d-464b-8ba3-a9ba01b45bd0.png" width="200">

***

## Let's build from here: :trophy:

#### 1. Now let's update the headline from "Hello new coder:)" to "Your application details".
```
<h2 nxHeadline="subsection-medium" class="nx-font-weight-light nx-margin-bottom-2m">
	Your application details
</h2>
```



#### 2. Next, change the red submit button to a purple one.
```
<button nxButton="cta" type="submit" (click)="openSubmitDialog()" [disabled]="formGroup.invalid">Submit</button>
```


#### 3. Finally, add a phone field and its validation.

_app.component.html_
```
<div nxCol="12,12,6">
	<nx-formfield nxLabel="Phone">
		<nx-phone-input countryCode="TH" formControlName="phone"></nx-phone-input>
		<nx-error nxFormfieldError> Please provide a valid phone number. </nx-error>
	</nx-formfield>
</div>
```
_app.module.ts_
```
import { NxPhoneInputModule } from '@aposin/ng-aquila/phone-input';
```
_app.component.ts_
```
phone: ['', Validators.required],
```
***
## Here is how our final app looks! :rocket: 

<img src="https://github.com/jibjunsu/frontend-exercise/blob/main/src/assets/insurance-app.PNG" width="500">