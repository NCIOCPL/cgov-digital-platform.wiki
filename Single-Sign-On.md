This page covers how to add users, here's some other related pages:

* [Single Sign On Deployment](Single-Sign-On-Deployment) 
* [Development Notes](Single-Sign-On-Development-Notes)
* [Provisioning new sites](Provisioning-Single-Sign-On-in-ACSF)

# Adding Users

1. Login as a user with the Administrator role.
1. In the Admin UI, navigate to `People` > `Add a new user`.
1. **Email addresss:** The user's email address. 😀
1. Enter the user's NIH login ID.
   * This is _not_ their email address.
1. **Password:** Enter a *strong* password.
   * Enter the same value in the "Confirm password" field.
   * The user will not need this password, but it **must** be a strong password.
   * Yes, having to setup a password is annoying. Hopefully it will go away when we disable Drupal login.
1. **Status:** set to "Active" (default).
1. **Roles:** select the user's roles.
   * Generally, this will be "Content Author" and "Content Editor"
   * Don't forget to check "Admin UI" so they can access the administrative menus.
1. Verify the "Enable this user to leverage SAML authentication" checkbox is set on.
1. **Time zone:** New York (the default) will probably be correct for _most_ users.
1. **URL alias:** Leave blank.
1. Scroll to the bottom and click the "Create new account" button.