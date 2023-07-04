# Innovation
One innovative and secure feature in web development is the utilization of a PHP command to create an admin. This feature allows developers to easily create an administrative user with specific privileges and access rights. It enhances security by enforcing controlled access to sensitive areas of a website or application. To create an admin, run `php artisan make:admin your_email your_password`. Keep in mind that the password must be a strong password. As an admin you can also register new users.

## Why a PHP artisan command
* To keep framework integration: Laravel is a popular PHP framework known for its robust security features. By using the built-in "php artisan" command, developers can leverage the framework's security mechanisms and best practices, ensuring a higher level of protection for the admin account.
* To keeo code consistency: By using the "php artisan" command, developers can maintain code consistency across the project. This ensures that all admin account creation logic follows a standardized approach, reducing the chances of introducing security vulnerabilities through inconsistent coding practices.
* Auditing and Logging: The "php artisan" command can be extended to include auditing and logging functionality, which helps track admin account creation activities and detect any suspicious or unauthorized changes. This enhances the overall security posture of the application.

## How to implement it
I used the following page as a source to make the implementation: https://medium.com/@ntimyeboah/how-to-write-an-artisan-command-in-laravel-to-register-a-super-admin-6005df661f73

1. Project Setup: Create one folder called 'Commands' under the 'Console' Folder. Then create a file called 'CreateAdmin.php'
2. Create a protected signature for the php artisan command. In this case, if the user does not provide an email or password, he will be assigned default credentials:
![image](https://github.com/anafaraco01/security4/assets/112822443/31dc0a23-ec43-4b4f-abb0-89d1a5299877)
3. Then, write a protected description for the command:
![image](https://github.com/anafaraco01/security4/assets/112822443/51f38d6a-275d-4bde-be93-8cfebc8f0a60)
4. Finally, we just need to create a function that will handle this command! For this, I will explain this function by sections.
* Assign the values submitted in the command to the variables:
![image](https://github.com/anafaraco01/security4/assets/112822443/215bff2b-ea6e-41db-883e-80fb8c41f13a)


