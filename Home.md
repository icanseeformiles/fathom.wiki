# Fathom
A library built on top of nutshell library. Contains functions to build and describe segments of any elements in a dataset.

The library excels at sorting out segments of subjects that could have a handful of attributes out of a population of thousands of possible attributes. This task can be computationally difficult for standard clustering algorithms because of the large matrix required for one-hot encoded attributes.

Imagine you want to segment grocery store customers into one of five groups based on which products they buy. The store may have tens of thousands of different products and each customer may only regularly buy twenty or so of those products. Obviously everyone's shopping cart is different. But are there similarities in some groups that we can mine from the data such as organic shoppers or buffet-only customers.

We could decide we want any number of segments. Five segments would give us more general categories, while twenty segments would give us more specific categories of customers. Better yet, we can build five general categories which contain twenty sub-categories.

Putting all the customers into a few categories is one thing. But the next challenge is to name this categories. Do do that we must have a way to describe the customers in each category and what makes them different from customers in the other categories.

This library provides functions for three major activities: Cluster, Plot, Describe

## Cluster

Given a set of true facts about a set of subjects (e.g. customers), a set of numeric values (embeddings) can be built about all subjects and all facts in the data set. Those numeric values can be used to mathematically cluster all subjects into a given number of clusters/groups/segments based on the facts known about each of those subjects. The set of facts can then also be used to describe those groups in the language of the known facts. For examples, these customers buy far more organic food and far less packaged/frozen food than other customers.

## Plot

## Describe







