#Pylint checker note

Want to discover:
* The purpose of checkers in pylint.  

* How checkers are used in PyTA.  

* Explain how a checker's methods are called, and why they're named `visit_*`.  

> There are two types of checkers:
* Raw checkers, which are analysing each module as a raw file stream (from pylint.interfaces import IRawChecker).
* AST checkers, which are working on an AST representation of the module (from pylint.interfaces import IAstroidChecker).  
We're using AST checkers in PyTA.  

> An AST checker is a visitor, and should implement visit_<lowered class name> or leave_<lowered class name> methods for the nodes it’s interested in. To get description of the different classes used in an ast tree, look at the ast package documentation. For each module, Pylint’s engine is doing the following:
* Give the module source file as a stream to raw checkers
* Get an AST representation for the module
* Make a depth first descent of the tree, calling visit_<> on each AST checker when entering a node, and leave_<> on the back traversal.  

* Explain *all* of the boilerplate that goes into writing your own custom checker.  

> The components of a checker:
* a name. The name is being used for generating a special configuration section of the checker, in case in has provided options.
* a priority that needs to be lower than 0. The checkers are ordered by the priority, from the most negative to the most positive.
* a message dictionary. Each checker is being used for finding problems in your code, the problems being displayed to the user through messages. The message dictionary should specify what messages the said checker is going to emit. It has the following format:
msgs = {'message-id': ('displayed-message', 'message-symbol', 'message-help')}
The message id should be a 5-digits number, prefixed with a message category. There are multiple message categories, these being C, W, E, F, R, standing for Convention, Warning, Error, Fatal and Refactoring. The rest of the 5 digits should not conflict with existing checkers and they should be consistent across the checker. For instance, the first two digits should not be different across the checker.
The displayed message is used for displaying the message to the user, once it is emitted. The message symbol is an alias of the message id and it can be used wherever the message id can be used. The message help is used when calling pylint --help-msg.  
* an options list (optional).


* Explain how an error detected by a checker is stored.  

> from pylint.checkers.utils import check_messages   
Uses decorator check_messages to store messages.  

Side note example:  
  
        @check_messages('assigning_to_self')  
        def visit_assign(self, node):  
            target = node.targets[0]  
            if isinstance(target, astroid.AssignName) and target.name == 'self':  
                args = node.lineno  
                self.add_message('assigning_to_self', node=node, args=args)    

is equivalent to  

    def check_messages('assigning_to_self):
        """decorator to store messages that are handled by a checker method"""
    
        def store_messages(visit_assign(self, node)):
            visit_assign.checks_msgs = 'assigning_to_self'
            return visit_assign()
        return store_messages  

Question: 
* What is checks.msgs? It only appears twice in pylint.
* Why use a decorator? It seems redundant. 
* In BaseChecker, linter=None is the default. What does self.linter.add_message in add_message do? What is a linter?

