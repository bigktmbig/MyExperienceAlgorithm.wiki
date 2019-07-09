================================================ cú pháp ở html
* (): dành cho các sự kiện: change, click, blur,... <input (change)="Update()" />
* []: binding 1 chiều : thay đổi value của input bằng biến inpvalue:// <input [value]="inpValue" />
* [()]: binding 2 chiều : thay đổi value của input bằng biến inpvalue:// <input [(ngModel)]="inpValue" />
* *: dùng cho câu điều kiện :If, For, ...:// <div *ngFor="let item of items" />