<table>
<tr>
  <td>Document status</td><td>DRAFT</td>
</tr>
<tr>
  <td>Document owner</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
<tr>
  <td>Designer</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
</table>

## High Level Architecture Vision
![Highlevel Architecture Vision](https://github.com/khdevnet/warehouse/blob/master/docs/Architecture/HighlevelArchitectureVision.png)

## Components
* [Facebook OAuth](https://developers.facebook.com/docs/javascript) - Authorization SDK from Facebook
* [Frontend Component](https://github.com/khdevnet/sw-frontend) - provides UI of application to end users
* [GraphQL Component](https://github.com/khdevnet/sw-graphql) - provides an API to interact with Frontend
* [Products Component](https://github.com/khdevnet/sw-products) - provides an API for Products CRUD operations
* [Checkout Component](https://github.com/khdevnet/sw-checkout) - provides an API for checkout order operations

## Future Improvments
* Add "Message bus" to avoid concurrency entity updating 