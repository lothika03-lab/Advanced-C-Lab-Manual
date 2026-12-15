# EXP NO 26: C PROGRAM TO DISPLAY STACK ELEMENTS USING LINKED LIST.
## Aim:
To write a C program to display stack elements using linked list.

## Algorithm:
1.	Define a structure Node with two members: data to store the integer value and next to point to the next node in the linked list.
2.	Declare a global variable head representing the starting node of the linked list.
3.	Define a function display to print the elements of the linked list.
4.	Declare a pointer p and initialize it with the head of the linked list.
5.	Use a while loop to traverse the linked list:
6.	Print the data of the current node.
7.	Move to the next node using the next pointer.

## Program:
```

#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void display()
{
    struct Node *p = head;

    if(p == NULL)
    {
        printf("Stack is empty");
        return;
    }

    printf("Stack elements are:\n");

    while(p != NULL)
    {
        printf("%d\n", p->data);
        p = p->next;
    }
}

int main()
{
    struct Node *a, *b, *c;

    a = malloc(sizeof(struct Node));
    b = malloc(sizeof(struct Node));
    c = malloc(sizeof(struct Node));

    a->data = 10;
    a->next = b;

    b->data = 20;
    b->next = c;

    c->data = 30;
    c->next = NULL;

    head = c;
    c->next = b;
    b->next = a;
    a->next = NULL;

    display();

    free(a);
    free(b);
    free(c);

    return 0;
}

```
## Output:

<img width="1167" height="551" alt="image" src="https://github.com/user-attachments/assets/ba910d2a-3fd1-4189-b938-b72200ac7aa4" />


## Result:
Thus, the program to display stack elements using linked list is verified successfully.

# EXP.NO 27: C PROGRAM TO POP AN ELEMENT FROM THE GIVEN STACK USING LINKED LIST.
## Aim:
To write a C program to pop an element from the given stack using linked list.

## Algorithm:
1.	Check for Empty Stack
2.	If head is equal to NULL, Print "Stack is empty."
3.	Else Proceed to the next step.
4.	Set head to point to the next node in the stack.

## Program:
```

#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *head = NULL;

void push(int value)
{
    struct Node *p = malloc(sizeof(struct Node));

    if(p == NULL)
        return;

    p->data = value;
    p->next = head;
    head = p;
}

void pop()
{
    struct Node *temp;

    if(head == NULL)
    {
        printf("Stack is empty");
    }
    else
    {
        temp = head;

        printf("Popped element: %d\n", head->data);

        head = head->next;

        free(temp);
    }
}

void display()
{
    struct Node *p = head;

    printf("Stack elements: ");

    while(p != NULL)
    {
        printf("%d ", p->data);
        p = p->next;
    }
}

int main()
{
    push(10);
    push(20);
    push(30);

    printf("Before pop:\n");
    display();

    printf("\n");

    pop();

    printf("After pop:\n");
    display();

    return 0;
}
```
## Output:

<img width="1286" height="467" alt="image" src="https://github.com/user-attachments/assets/f34e2283-ad04-4c4d-823c-a56a42c4211e" />


## Result:
Thus, the program to pop an element from the given stack using linked list is verified successfully.

# EXP NO:28 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING LINKED LIST.
## Aim:
To write a C program to display queue elements using linked list.
## Algorithm:
1.	Check if Queue is Empty
2.	Display Queue Elements
3.	Print the data of the current node pointed to by front
4.	Update front to point to the next node.
5.	End the display function.

## Program:
```

#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void display()
{
    struct Node *p = front;

    if(front == NULL)
    {
        printf("Queue is empty");
        return;
    }

    printf("Queue elements are:\n");

    while(p != NULL)
    {
        printf("%d\n", p->data);
        p = p->next;
    }
}

int main()
{
    struct Node *a, *b, *c;

    a = malloc(sizeof(struct Node));
    b = malloc(sizeof(struct Node));
    c = malloc(sizeof(struct Node));

    a->data = 10;
    a->next = b;

    b->data = 20;
    b->next = c;

    c->data = 30;
    c->next = NULL;

    front = a;
    rear = c;

    display();

    free(a);
    free(b);
    free(c);

    return 0;
}
```
## Output:

<img width="1092" height="535" alt="image" src="https://github.com/user-attachments/assets/d4059365-6653-4876-a1e7-5f704669a1f7" />

## Result:
Thus, the program to display queue elements using linked list is verified successfully.

# EXP NO:29 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING LINKED LIST

## Aim:
To write a C program to insert elements in queue using linked list

## Algorithm:
1.	Allocate Memory for New Node
2.	Set Data and Next Pointer
3.	Check if Queue is Empty
4.	Set both front and rear to point to the new node p.
5.	Set the next pointer of the current rear to point to the new node p.
6.	End of Enqueue Operation

## Program:

```

#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;
struct Node *rear = NULL;

void enqueue(int value)
{
    struct Node *p;

    p = malloc(sizeof(struct Node));

    if(p == NULL)
    {
        printf("Memory allocation failed");
        return;
    }

    p->data = value;
    p->next = NULL;

    if(front == NULL)
    {
        front = rear = p;
    }
    else
    {
        rear->next = p;
        rear = p;
    }
}

void display()
{
    struct Node *temp = front;

    printf("Queue elements: ");

    while(temp != NULL)
    {
        printf("%d ", temp->data);
        temp = temp->next;
    }
}

int main()
{
    enqueue(10);
    enqueue(20);
    enqueue(30);

    display();

    return 0;
}

```
## Output:

<img width="1242" height="517" alt="image" src="https://github.com/user-attachments/assets/794c1ca0-24d1-405b-9743-8b7b66eba1d0" />

## Result:
Thus, the program to insert elements in queue using linked list is verified successfully.

# EXP NO:30 C FUNCTION TO FIND THE PEEK OF QUEUE USING LINKED LIST.

## Aim:

The aim of this function is to retrieve the "peek" (the front element) of a queue implemented using a linked list

## Algorithm:

1.	Check if the queue is empty:
	- If the queue is empty (i.e., the front pointer is NULL), return an error or a message indicating that the queue is empty.
2.	Access the front element:
	- If the queue is not empty, return the data stored in the front node of the linked list (i.e., the element at the head of the queue).

## Program:

```

#include <stdio.h>
#include <stdlib.h>

struct Node
{
    int data;
    struct Node *next;
};

struct Node *front = NULL;

void enqueue(int value)
{
    struct Node *p, *temp;

    p = malloc(sizeof(struct Node));

    if(p == NULL)
        return;

    p->data = value;
    p->next = NULL;

    if(front == NULL)
    {
        front = p;
    }
    else
    {
        temp = front;

        while(temp->next != NULL)
            temp = temp->next;

        temp->next = p;
    }
}

int peek()
{
    if(front == NULL)
    {
        printf("Queue is empty\n");
        return -1;
    }

    return front->data;
}

int main()
{
    int result;

    enqueue(10);
    enqueue(20);
    enqueue(30);

    result = peek();

    if(result != -1)
        printf("Peek element = %d", result);

    return 0;
}
```
## Output:

<img width="1152" height="597" alt="image" src="https://github.com/user-attachments/assets/7fbeca59-8996-4f7b-a286-f8c9e2d0644a" />



## Result:

Thus, the program to retrieve the "peek" (the front element) of a queue implemented using a linked list is verified successfully.
