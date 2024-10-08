This app is being developed as Full Stack: React on the front end, Node for the backend and server, and MongoDb holding the data. Hosting is currently on Heroku to provide a simple pipeline and deployment process. The internal API is served on the same domain.

The technologies were selected with a few things in mind: 1) To be beginner friendly, yet be using robust industry standards, 2) To provide a framework and platform for all other brigades to use as a service (and a great first project for their volunteers!), and 3) To ease the development process through containerization.

---

### Stack

#### Front End

- [React](https://reactjs.org/docs/getting-started.html)
- [React Router](https://reactrouter.com/)
- [React Hooks](https://reactjs.org/docs/hooks-intro.html)
- [React Context](https://reactjs.org/docs/context.html)
- [Sass](https://sass-lang.com/)
- [Vite](https://vite.dev/)
- [MUI](https://mui.com/)

#### Back End

- [Node](https://nodejs.org/en/)
- [Express](https://expressjs.com/en/starter/installing.html)
- [Mongoose](https://mongoosejs.com/docs/index.html)

#### Database

- [MongoDB](https://docs.mongodb.com/manual/tutorial/getting-started/)

#### Testing

- [Mocha/Chai](https://mochajs.org/?msclkid=c9e0cc41cf3811ec93c74c7774054b15)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro)

#### Infrastructure

For all versions and environments, domain services are handled by AWS Route 53 and dev and prod mongodb are on [mongodb atlas](https://www.mongodb.com/atlas).

- [Docker](https://www.docker.com/)
- [Heroku](https://devcenter.heroku.com/categories/reference)
- [AWS Elastic Container Service](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Mailhog](https://github.com/mailhog/MailHog?msclkid=b84d0733cf3e11ecb2eae56bc5c46b7e)
- [AWS Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)

##### Infrastructure v.3 Dev

https://dev.vrms.io/ is deployed to the aws incubator-prod cluster as the [vrms-backend-dev](https://us-west-2.console.aws.amazon.com/ecs/home?region=us-west-2#/clusters/incubator-prod/services/vrms-backend-dev/details) and [vrms-client-dev](https://us-west-2.console.aws.amazon.com/ecs/home?region=us-west-2#/clusters/incubator-prod/services/vrms-client-dev/details) services.

##### Infrastructure v.3 Prod

https://www.vrms.io/ client and backend are deployed to Heroku. It's unclear currently who owns this account. For the next v.3 production release, the goal is to deploy the client and backend to the aws incubator-prod cluster.

#### Authentication

- Email link sign-on - v.3
- [AWS Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/getting-started-with-cognito-user-pools.html) - v.4

#### APIs

- Meetup
- LinkedIn
- Github

---

[Back to Home](https://github.com/hackforla/VRMS/wiki/Home)
