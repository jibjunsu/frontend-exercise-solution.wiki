#### 1. Let's start your new workspace with the following options:
* Context URL, paste it with this:
```
https://github.com/jibjunsu/frontend-exercise/tree/main
```
* Editor and Class, keep it set to default.

#### 2. Now let's update the headline from "Hello new coder:)" to "Your application details"
```
<h2 nxHeadline="subsection-medium" class="nx-font-weight-light nx-margin-bottom-2m">Your application details</h2>
```
#### 3. Let's change the red submit button to a blue one.
```
<button nxButton="cta" type="submit" (click)="openSubmitDialog()" [disabled]="formGroup.invalid">Submit</button>
```
