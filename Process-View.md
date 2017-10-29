The process view illustrates the dynamic aspects of the system, by describing the system's processes. Focus is put on the system's communications that occur at run-time. Sequence Diagrams are the main diagrams used to depict these processes, and relate closely to the sequence of events described in the use cases.

# Sequence Diagrams

## Sign Up Sequence Diagram  

[[images/SignUpSequenceDiagram.jpg]]  

The diagram above depicts the sequence of a user signing up to use the platform: 
 
1.  The user begins by inputting their details on the sign up form  
2.  If their details are invalid, the user is notified of the invalid details entered
3.  Otherwise, a new user record is created in the database

## Make Evaluation Sequence Diagram

[[images/MakeEvaluationSequenceDiagram.jpg]]

The diagram above depicts the sequence of a user making an evaluation on the platform:

1.  The user begins by inputting the details of the house being evaluated
2.  The most up to date set of weights (from the neural network) is then retrieved from the database
3.  A new Evaluation record is then created in the database (with reference to the weight set used)

## View Evaluation Sequence Diagram

[[images/ViewEvaluationSequenceDiagram.jpg]]

The diagram above depicts the sequence of a user viewing an evaluation they have made on the platform:

1.  The user begins by selecting the evaluation to be viewed
2.  A new view evaluation activity is then created, and sent the ID of the evaluation to be viewed
3.  The evaluation's details are then retrieved from the database
4.  The details are displayed to the user