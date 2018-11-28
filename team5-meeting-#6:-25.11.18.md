# Planning a work-schedule for sprint1

## Modeling of the Parking project

In this section we modeled the project:
* defined relevant modules 
* discussed about future relevant modules-connections via databases

The initial model is:
![Parking project: initial modeling](https://ibb.co/JBmcF9m)

The main modules are:
* Parking: an object that represents a parking slot
* User: an object that represents a user in the system (a user can be a tenant (renting a parking) and\or be a landlord (suggest his own parkings for renting)
* Transaction: an object that represents a transaction between a tenant and a landlord, including all of the relevant details.

## Definition of strater issues and goals for Wednesday, 2018-11-28
The main goal we defined for Wednesday's lesson is as follows- for each main module we defined:
* create a relevant class
* create a relevant test-class
* define class fields
* define class getters & setters
* define 3-5 methods supplying some basic functionality
* add some basic tests (getters & setters , basic methods)

We decided that we will work on this goal in pairs: Shaked and Shalev will work on "Parking", Or and Igor will take "User", Lior and Nir will define "Transaction".

On wednesday, after Yossi will give us some more details about users' stories, we will discuss each of the teams' progress, will agree on the structure of these modules and make an integration between them in order to move on to more advanced features.

## Agreements about gitflow conventions

As discussed in class on last Wednesday, we agreed that each module\feature should be developed in a designated branch, and when finished, the merge request should be accepted by 1-2 team members who didn't work on that part of the project.
We also refreshed our pull/push conventions, as we described in details in this wiki: https://github.com/TechnionYP5779/team5/wiki/Push-Procedure
