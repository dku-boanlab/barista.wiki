1.Socket binding errors of zmq_bind in micro-kernel mode.

`l2-learning_1  | main: Activated l2_learning
l2-learning_1  | init_app: Application configuration file: config/applications.conf
l2-learning_1  | main: Initialized l2_learning
l2-learning_1  | [init_app_event:418] zmq_bind: Address already in use
l2-learning_1  | main: Failed to initialize the external app event handler
l2-learning_1  | L2 learning application is terminated`


If you use TCP ports which ranges are among 6011, 6021, 6031, 6041 (it may arise when you use ssh -Y option), 
they may conflict with Barista's message queues, which are used for communication of containerized applications.
