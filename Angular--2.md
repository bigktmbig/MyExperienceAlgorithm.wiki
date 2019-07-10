================================================ cú pháp ở html
* (): dành cho các sự kiện: change, click, blur,... <input (change)="Update()" />
* []: binding 1 chiều : thay đổi value của input bằng biến inpvalue:// <input [value]="inpValue" />
* [()]: binding 2 chiều : thay đổi value của input bằng biến inpvalue:// <input [(ngModel)]="inpValue" />
* *: dùng cho câu điều kiện :If, For, ...:// <div *ngFor="let item of items" />
===================================================2019/07/10 validate match password
import { FormGroup } from '@angular/forms';

// custom validator to check that two fields match
export function MustMatch(controlName: string, matchingControlName: string) {
    return (formGroup: FormGroup) => {
        const control = formGroup.controls[controlName];
        const matchingControl = formGroup.controls[matchingControlName];

        if (matchingControl.errors && !matchingControl.errors.mustMatch) {
            // return if another validator has already found an error on the matchingControl
            return;
        }

        // set error on matchingControl if validation fails
        if (control.value !== matchingControl.value) {
            matchingControl.setErrors({ mustMatch: true });
        } else {
            matchingControl.setErrors(null);
        }
    }
}