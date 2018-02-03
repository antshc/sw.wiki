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

## Goals
Capability to display available products that can be added, edit removed and filtered.

## Requirements
* [As a user I want to be able access data in flexible way](https://github.com/khdevnet/warehouse/milestone/1)
* [As a user I want to be able see a list of products](https://github.com/khdevnet/warehouse-products/milestone/1)
* [As a user I want to be able to have access to this application after being authenticated](https://github.com/khdevnet/warehouse/milestone/3)
* [As a user I want to be able to see product information in user friendly way](https://github.com/khdevnet/warehouse/milestone/4)
* [As a user I want to be able host service in kubernetes](https://github.com/khdevnet/warehouse/milestone/5)

## Components
* [Frontend Component](https://github.com/khdevnet/warehouse-frontend) - provides UI of application to end users
* [GraphQL Component](https://github.com/khdevnet/warehouse-graphql) - provides an API to interact with Frontend
* [Products Component](https://github.com/khdevnet/warehouse-products) - provides an API for Products CRUD operations

## Questions
| From          | Question      | Outcome|
| ------------- |:-------------| :-----|
| @khdevnet     | Do we have roles for authenticated users? | @vlad_supp Yes, it will implemented after products relate stories|
| @khdevnet     | Do we have multiply products remove? |  |
