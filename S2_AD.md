# Architectural Design

![Architectural Design](https://github.com/ISIS3510-202320-Team31/Wiki/assets/62764177/02c0f56b-cb02-473f-97ec-71745f600092)

Source layer: This layer contains the data sources, such as databases, APIs, and other systems. The source layer is responsible for providing access to the data in a way that is independent of the other layers.

Model layer: This layer contains the business logic of the system. It is responsible for transforming the data from the source layer into a format that can be used by the analytics layer. The model layer may also contain caching and other performance-enhancing features.

Analytics layer: This layer is responsible for providing insights into the data. It may contain dashboards, reports, and other tools for data visualization and analysis.

This architecture has a number of advantages, including:

Separation of concerns: The separation of the system into three layers makes it easier to develop, maintain, and scale. Each layer can be developed and maintained independently, and the system can be scaled by adding more resources to the appropriate layer.
Flexibility: The architecture is flexible enough to accommodate a variety of data sources and analytics tools. The source layer can be easily changed to support new data sources, and the analytics layer can be easily changed to support new analytics tools.
Performance: The architecture can be optimized for performance by caching data in the model layer and using other performance-enhancing features.
The image also shows a connection between the analytics layer and the dashboard. This connection allows the dashboard to display data from the analytics layer.

Overall, the architectural design you provided is a well-designed and flexible architecture that can be used to build a variety of data-driven systems.

Rationale:

This architecture is well-suited for systems that need to provide insights into large amounts of data. The separation of concerns makes it easier to manage and scale the system, and the flexibility of the architecture allows it to be adapted to a variety of data sources and analytics tools.


---

Backlog (describir cada component y por que)

- Analytics Layer

The analytics layer in the architectural design diagram is the layer that is responsible for gathering and analyzing data. It is where data is processed in order to extract insights and answer business questions.
As it is seen, the analytics layer contains two dashboards: Crashlytics Dashboard and Performance Dashboard. These dashboards are used to visualize and analyze data related to software crashes and performance.
The analytics layer can also be used to perform more advanced analytics. This can be used to identify trends, patterns, and correlations in the data that would not be evident from simple visualization.


- Source Layer


This layer contains the data sources, such as databases, APIs, and other systems required by the app. The source layer is responsible for providing access to the data in a way that is independent of the other layer. The Django Backend service is in charge of business logic and validation before accessing the DB, and also provides processing required by the app. A Relational DB is required for the type of data stored and required by Hive. 

- Service Adapter 

In Flutter, a service adapter is employed to fetch data from the repository and populate Data Transfer Objects (DTOs). This is made possible through the utilization of Data Access Objects (DAOs), which leverage the service adapter to transform backend responses into DTOs. This approach empowers various DAOs to access information from the backend and seamlessly convert it from JSON format into DTO objects.

- Singleton

With this design pattern, we seek to create a single instance of an object that allows access to data by http requests.For this we use Retrofit with the Lazy extension that allows us to deliver the same information of an object from the first time it was created and ensure the same connection for all the classes that require it.

- DTO

DTOs (Data Transfer Objects) are classes used to transport data between application layers. These objects are used to encapsulate data and send it from one layer of the application to another, such as from the model to the presentation layer or vice versa. In this case, it is used to send data obtained from the data source to the other layers.

- DAO

The DAO architectural pattern is responsible for managing the representation of data access operations within an application. It achieves this by encapsulating the low-level data access details and providing a clean, abstract interface for higher-level components, such as repositories or services, to interact with data sources. DAOs promote separation of concerns, enabling efficient testing, flexible data source switching, and code reusability. They communicate with service adapters by receiving them as dependencies and employing abstractions to ensure data source independence while also handling error scenarios and data transformations as needed.


- Repository

The repository component acts as an intermediate layer between the application and the data source, such as a database. Its main function is to abstract data access and provide an interface that allows the application to interact with data independently of the underlying source. This simplifies data management, enhances modularity, and makes unit testing easier, as the data access logic is encapsulated within the repository.


- Factory

The factory component is responsible for creating and providing specific objects or components throughout the application. It functions as a factory that dynamically produces instances of classes or components, based on the provided parameters or internal logic. This allows for flexibility and encapsulation, as the creation details are hidden from the client requesting the component. In this way, the factory component simplifies object creation and manages complexity, promoting code reuse and effective organization within the system.


- MVVM 

This model uses the Model-View-ViewModel pattern to separate the application's business and presentation logic from its user interface. We decided to use this to separate all the views and models, which means that when my model needs to change, it does it without the view to change, and the same work vice-versa.


