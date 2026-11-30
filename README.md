# Contact App
**Contacte App**
It is a cross-platform application developed with Ionic, Cordova, Angular, fireBase technologies **(As part of an academic project)**.
Our application provides its users with a telephone contact management, where the user can do the following activities:
1. Create your own account.
2. log in to your account.
3. add contacts and specify the service...
4. share a contact with the network.
5. add a contact as a favorite and have it local DATABASE.
6. manage profile.
7. contact a contact by phone or email.
8. share location with a contact>

## SignUp activity
![SignUp activity](./SnapShoots/singup.jpg)


## SignIn activity
![SignIn activity](./SnapShoots/sinin.jpg)
 

## Menu
![Menu](SnapShoots/menu.jpg)

## Menu
![Menu](SnapShoots/menu.jpg)

## Personal Contacts
![Personal Contacts](SnapShoots/Contacts.jpg)

## Personal Contacts
![Personal Contacts](SnapShoots/Contacts.jpg)

## Details Of Contacts
![Details Of Contacts](./SnapShoots/detailContacts.jpg)![Details Of Contacts](./SnapShoots/detailContacts2.jpg)


## Favorite Contacts
![Favorite Contact](SnapShoots/Favorite%20Contacts.jpg)

## Recommended Contacts
![Recommended Contacts](SnapShoots/recommended%20contacts.jpg)

## Contact Option
![Contact Option](SnapShoots/DetailsExtraOption.jpg)

|                          **CallOption**                    | **Email Option**                                        | **Share Localisation Option**                                 |
|----------------------------------------------|--------------------------------------------------|-----------------------------------------------------------|
| ![CallOption](SnapShoots/CallOption.jpg) | ![Email Option](SnapShoots/email%20Option.jpg) | ![Contact Option](SnapShoots/ShareLocalisationOption.jpg) |

## Development and CI

The project uses Node.js 16.20.2 with npm. Install the locked dependencies and create a production build with:

```sh
npm ci
npm run build -- --configuration=production
```

GitHub Actions runs the production build on pushes and pull requests. Successful runs publish the web build (`www/`) as a downloadable artifact. Deployment is not configured because the project does not specify a hosting or app-store target.
