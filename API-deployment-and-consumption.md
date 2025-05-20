# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you can either

* Include an auxiliary service that interacts with your API (and possibly the client). More information in Exercise 4.
* Deploy your web api in a production environment, as explained in Exercise 3

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Deploy an API in a production environment </li>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client is an app, which allows the users to browse a restaurant's menu and log in to an account to make food orders or table reservations for the restaurant. The goals of the application are to provide the ability to browse the menu, reserve tables at the restaurant, or order items from the menu for a customer. The users can browse the menu as a guest without logging in, but making reservations and orders requires making an account. The API provides all the functionality listed above. The app features a clean aesthetic and a intuitive user interface, making it desirable for the users.

It also allows the restaurant staff to manage the website and keep track of orders and reservations. The app provides the ability to view all reservations, view all orders and update their status accordingly, and add new tables and modify existing ones. The staff can also modify the menu, by adding new, modifying and deleting items. The app provides a simple and efficient way to track orders and reservations, as well as making changes to the menu in real time, making it useful to restaurant staff.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
To make the diagram, listing allowed operations makes the planning easier.
List of allowed operations per type of user: (the allowed operations mostly accumulate)

Without logging in as a customer:
- Browse the menu of the restaurant (GET menuitems)
- Create an account and log in (POST users)

Logging in as a customer:
- View and delete own account (GET, DELETE users/<id>)
- View or create own orders (GET, POST orders)
- Also choose items for own orders (POST orderitems)
- Create a reservation (POST reservations)
- View, edit and cancel own reservations (GET, PUT, DELETE reservations)?

Logging in as an admin (restaurant staff etc.):
- View all reservation (GET reservations)
- Edit orders, by changing "status" accordingly (PUT orders)
- Add/edit menu-items (POST, PUT, DELETE menu-items)
- View and edit table list (GET, POST, PUT, DELETE tables)

![useCase drawio](https://github.com/user-attachments/assets/f7ee4193-25d7-4069-8f09-8fa457bde810)

---

## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---
Hand drawn plans for the client. There was no need for a more complex plan, so hand drawing was the most efficient method.

![1746452530283](https://github.com/user-attachments/assets/db7fc5c9-b985-4b0d-93c0-0475e07b7aee)
---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)
</bloquote>

</details>

![screenFlow drawio](https://github.com/user-attachments/assets/2709bdd1-872b-4244-a6c7-601487762bbd)

![screenFlowUser drawio](https://github.com/user-attachments/assets/82f32e77-91c2-4350-a8eb-1c87adba9cb7)

![screenFlowAdmin drawio](https://github.com/user-attachments/assets/2c76ccc9-eaf6-4891-bf2c-0c5910f4265a)

---


## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

The client is also deployed [here](https://burgirsclient.2.rahtiapp.fi/).

Logged in User viewing the menu

![image](https://github.com/user-attachments/assets/9f03f3df-c148-48b0-ab57-0299b94b3fa5)

Logged in User making a new order

![image](https://github.com/user-attachments/assets/b41d8847-b213-4c55-8b06-b0cdb5a7dd94)

Main admin panel

![image](https://github.com/user-attachments/assets/c6a93ce4-67b4-4a58-80fb-28cbf9cd5a14)

Admin editing an order status

![image](https://github.com/user-attachments/assets/59fd3568-228e-4c5c-a052-7c1829967e8c)

---


# Web API production deployment


## Deployment architecture
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide an architecture diagram of the system ready for production deployment, including all the different components as well as their connections. 


</bloquote>

</details>

---

:pencil2: *Add your diagram here*

The API is deployed to CSC Rahti as a docker container. The client is deployed as a separate Docker container to Rahti as well. The API runs inside the docker container using gunicorn on [https://burgirs.2.rahtiapp.fi/](https://burgirs.2.rahtiapp.fi/), to which the client then sends requests.

![image](https://github.com/user-attachments/assets/e3e0befb-f514-4d39-b39e-7a266c80d727)

---

### Tools description

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List all components you are using and a description of the role and functionality that this component has in the system. Explain why this component is necessary for and list alternatives. 

</bloquote>

</details>

---
- Our first component is the API itself, and it's the key functionality of the system.
- The client is deployed in a separate Docker container. Alternatively it could be run locally on the user's computer. The client is made with Vite + React, using TypeScript. Any other web framework would have worked as well, or no framework at all. It could also be a mobile application.
- Our database is SQLite, so it runs in the same container as the API. Here we could have used something more advanced, like PostgreSQL, to make it easier to handle write permissions in Rahti.
- We are using CSC Rahti, so it handles all the networking and container management. Docker is used for easy deployment to Rahti, but we could have setup a VM and deploy the API using nginx without containers. Doing this would have made it easier to get the required permissions to write to the DB, as we would have more control. But it could have otherwise been more time consuming.
---

## Deployment

<details>
<summary>
:computer: Content that must be included in this section
</summary>

<bloquote>
You must deploy the Wep API in environment similar to the one proposed in Exercise 3 and show that is working
&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
<strong>The code repository must contain: </strong>
<ol>
	<li>Scripts needed to setup the environment and deploy the web apit&nbsp;</li>
	<li>Software needed to create and maintain the certificates </li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>List of components that must be installed</li>
			<li>How to setup the environment</li>
			<li>How to deploy the web api into the environment</li>
			<li>How to run the different tests to check that your environment is properly configure</li>
		</ul>
	</li>
</ol>
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil: *Do not need to write anything here. Deploy your API and include all necessary files in the repository*

---


## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 


- Markus: I used ChatGPT for coming up a solution for browsing through the resource pages of the API, as the resources are paginated due to using Django REST framework and a single GET request would only return five at a time. Also, GitHub Copilot in Visual Studio Code suggested the docstrings for most of the used functions.
---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Making the wiki for this section, updating old sections|Matias|7 h| 
|Rest framework and Rahti deployment/configuration for API and client|Eemeli|16h| 
|Developing the client, studying React and TypeScript|Markus|20h| 
||||