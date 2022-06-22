### Use your words

You cannot solve a problem, let alone specify a system, without an adequate and sufficiently precise vocabulary.

Consider the problem of computing the area and eccentricity of an ellipse. You may already know how to do this and, if not, you can surely google up the answer.

But humor me for a moment and pretend that you don't remember exactly how and you're at a cafe with a shitty internet connection.

You draw this picture and ponder for a moment...

[[images/lesson-01/10.png]]

Well, we know there must be a center, but that's not much to compute with.

Let's add in some ellipse semantics.

[[images/lesson-01/20.png]]

Now that we have an adequate vocabulary, we are in a position to solve the problem. In fact, once we discover the semantics we need, the problem practically solves itself.

### Modeling a vocabulary

We model the vocabulary or, if you want to sound smart, "semantics" of our problem space with a class model. We use a class model rather than an ontology since we are interested in more than just compiling a network of related terms.

We're ultimately going to use our semantics to define executable behavior and computations. So we'll also need to capture the rules and constraints that apply to our terminology. A class model does this by allowing us to define precise relationships and constraints defined on multiplicity and attribute value ranges.

So that's what we're up to here—building a powerful semantic model that defines our subject matter and then using that as a foundation for defining executable behavior.

### An example class model

Let's say that we are building an air traffic control system that, as one of its requirements, assigns aircraft to available runways for takeoff. We are going to keep this example super simple, so that's all we care about in this example. Assigning aircraft to a runway for takeoff.





