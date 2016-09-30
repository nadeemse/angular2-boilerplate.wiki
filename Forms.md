There are two ways to build forms in Angular 2, namely template-driven and model-driven.

> # Model-Driven or Template-Driven?

It depends on. If you are not doing unit testing (of course you should!), or you have the simple form, go ahead with template-driven forms.

> # Template-Driven Approach 

### Introduction
We will build a Login form to capture user login data based on ## Login Model class that exist in path "core/models/login" & account.service Service class that exist in "core/services/account.service".

> Before Start working on Template Driven forms Don't forget to import "FormsModule" and add into "imports" array for reference check account.module.ts file in "account/account.module.ts"

` import { FormsModule } from '@angular/forms';`

Here's the account module for our application:

`import { NgModule } from '@angular/core';`
`import { ReactiveFormsModule, FormsModule } from '@angular/forms';`

`import { AccountComponent } from '../account/account.component';`
`import { SignupComponent } from '../account/signup/signup.component';`
`import { LoginComponent } from '../account/login/login.component';`
`import { ForgotPasswordComponent } from '../account/forgot-password/forgot-password.component';`
`import { ProfileComponent } from '../account/profile/profile.component';`

`import { accountRouting } from '../account/account.routing';`

`import { SharedModule } from '../shared/shared.module';`

`@NgModule({`
    `declarations: [`
        `AccountComponent,`
        `SignupComponent,`
        `LoginComponent,`
        `ForgotPasswordComponent,`
        `ProfileComponent`
    `],`
    `imports: [SharedModule, FormsModule, ReactiveFormsModule, accountRouting]`
`})`
`export class AccountModule {}`


# The HTML View

This is how our HTML view will look like.

`<form rid="barrat-login" (ngSubmit)="onSubmit(form.value)" #form="ngForm">`
                                            `<fieldset>`
                                                `<div class="form-group">`
                                                    `<input class="form-control" [ngModel]="loginModel.userName" placeholder="E-mail" name="email" type="email" autofocus="">`
                                                `</div>`
                                                `<div class="form-group">`
                                                    `<input class="form-control" placeholder="Password" name="password" type="password" [ngModel]="loginModel.password">`
                                                `</div>`
                                                `<div class="checkbox">`
                                                    `<label>`
                                                        `<input [ngModel]="loginModel.rememberMe" name="remember" type="checkbox" value="1">Remember Me`
                                                    `</label>`
                                                `</div>`
                                                `<!-- Change this to a button or input when using this as a form -->`
                                                `<button class="btn btn-sm btn-success" type="submit" [disabled]="!form.valid">Login</button>`
                                            `</fieldset>`
                                        `</form>`

> For more information visit 
https://angular.io/docs/ts/latest/guide/forms.html



