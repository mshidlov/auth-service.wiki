## What is Account Linking?
Account linking is a feature that allows you to associate different login methods to the same account. 
For example, users could log in to the same application account with two different SSO providers, like Google and GitHub.

## What is Automatic Account Linking?
Automatic account linking is a feature that allows you to associate different login methods to the same account when a user tries to log in using a different authentication method than the one they originally signed up with.

For example, users sign in with Google SSO and then try to log in to the application with GitHub SSO. With Automatic Account linking, the application can automatically log the user into the existing account if the email identifier is identical.

## Why do we only support Authenticated Account Linking?
While Automatic Account Linking can provide a seamless user experience by allowing users to associate different login methods to the same account, there are several reasons why _**we do not support automated account linking**_ and support only authenticated account linking.

1. **Security:** If not implemented correctly, automated account linking can potentially lead to unauthorized access. For instance, if two accounts are automatically linked based on the same email ID, an attacker who gains access to one account could potentially gain access to the other. We add an extra layer of security by requiring users to authenticate before adding a new login method.
2. **User Consent:** It’s important that users have control over their accounts and understand what’s happening with their data. Automated account linking could potentially link accounts without the user’s explicit consent or knowledge. By requiring authentication before adding a new login method, we ensure that the user is aware and in control of the changes to their account.
3. **Privacy:** Automated account linking protection measures could potentially infringe on a user’s privacy by exposing the fact that an account with the same email address exists and lead to email scraping. By requiring user authentication, we respect the user’s privacy and keep the application email base disclosed.

We prioritize user privacy and security. Hence, we only allow authenticated users to add login methods. This ensures that our users have full control over their accounts and that their data remains secure.