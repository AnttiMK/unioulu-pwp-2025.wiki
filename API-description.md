# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>


</bloquote>

</details>

---

We will implement an online restaurant order management system API. A restaurant using this can use it to keep track of their orders, inventory, and reservations. Users can make reservations and order food using their names. After reserving a table, the users can check the table number, and see the status of their order.

The motivation for coming up with this idea is realizing how needed these kinds of services are and how useful it would be to create one. We thought that it would be interesting to develop one such a system ourselves. 

**POST-MEETING EDIT**:

Simplified and more uniform project core idea:

A restaurant using this can use it to keep track of their menu, orders, seatings (tables), and reservations.

End-users can utilize this API in viewing a restaurant's menu, and in making reservations and orders, and view important information about them.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

![image](https://github.com/user-attachments/assets/48ba6e74-3553-4ef5-b255-b5b2a06020fe)

The API allows users to reserve tables and place orders. The order system database contains tables of tables, menu, ingredients, users, orders, reservations.

Tables have size, ID, and availability.

Menu contains a list of food items with IDs, names and descriptions, prices, and ingredients.

Users have IDs, names, and reservations made by them.

Ingredients have IDs, names, and the number available

Reservations have IDs, number of people, date and time, duration, and reservation submitter(user)

Users make Reservations. Reservations are linked to a specific User (submitter). Each Order is placed by a User.
Table is linked to the reservation id. Order contains Menu Items and Menu Items consist of Ingredients. When an Order is placed, the Ingredients required for the Menu Items are consumed. Table is linked to an Order. Staff can see reservations, orders, and the number of available ingredients.

The database is linked to some business logic of the restaurant that uses this API. Through HTTP requests and responses, the business logic can then be linked to clients, for both restaurant customers and staff. 

**POST-MEETING EDIT**:

"Ingredients" became obsolete, and was replaced by "Order Items", which tells how many of each item are included in an order. Order item includes its ID, the ID of the menu item and how many of that item are there.

Things like "table having availability" and "users having reservations" were replaced by placing queries that show if a table is in use for a certain time already, or filtering reservations by the user ID.

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

Restaurant customers can use the API with, for example, a phone app to reserve tables, view the menu and place orders beforehand. The user will reserve a table with their name, and can place an order for the food. This will allow the restaurant to start preparing the food before the reservation starts, leading to decreased waiting times for customers. The restaurants can use the API to manage the orders, and their inventory. It could also provide business analytics based on the sold food and cost of ingredients. These would be estimates, as the true amount of ingredients used will vary.

**POST-MEETING EDIT**:

Simplified to users being able to create orders and reservations, but not specifically linking orders into reservations or vice versa, as there would be a need for unexploitable logic for cases such as users creating orders and reservations but never appearing, and if orders and reservations were combined, there could be great number of wasted food.

A restaurant client could use this service in showing a menu, have options for users to create the orders and reservations, and "admin" pages for managing their restaurant.

Ingredient-managing was cancelled for now as the amounts of ingredients used are estimates, and if a menu item became unavailable due to the API mistakenly showing "out of ingredients", it would reduce customers. This is maybe something the business logic has to figure out.

We thought of the possibility of a food delivery service gaining information through this API about the orders to deliver, if we introduced an option to select between making in-restaurant or take-away orders.

---


## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

The GloriaFood API is used by 20,442 restaurants, according to their website. We couldn't find any detailed documentation, as it is closed source. But based on the application domain we assume that it is a CRUD REST type API. It isn't used by any large chain, but rather by smaller individual restaurants. It provides online ordering and delivery, and order ahead with table reservations. The API is designed to be used with a smartphone on the restaurant side, and with a smartphone or browser on the customer side.

[https://www.gloriafood.com/online-food-ordering-and-delivery-system](https://www.gloriafood.com/online-food-ordering-and-delivery-system)

[https://docs.opentable.com/](https://docs.opentable.com/)

**POST-MEETING EDIT**:

Some examples found for some functionalities of our plan:

[Hapio](https://hapio.io/), API for booking, could function as an example for our reservation feature.

[Yelp Reservations API](https://docs.developer.yelp.com/docs/reservation), allows integration of Yelp's reservation functions into other applications

[Toast Menus API](https://doc.toasttab.com/doc/devguide/apiGettingMenuInformationFromTheMenusAPI.html), enables restaurant menu retrieval

[Google FoodMenu](https://developers.google.com/my-business/reference/rest/v4/FoodMenus), allows menu management

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Writing|Eemeli|3h| 
|Writing, Creating the Diagram|Markus|3h| 
|Writing|Matias|3h| 
|Writing and ideation|Antti|3h| 
|||| 