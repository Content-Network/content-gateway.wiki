> 📘 This document contains the list of _domain terms_ that we use in this project.

## CG

Short for [Content Gateway](#content-gateway)

## CGA

Short for [Content Gateway API](#content-gateway-api)

## CGL

Short for [Content Gateway Loader](#content-gateway-loader)

## Content Gateway

The _Content Gateway_ (this project) is responsible for loading, aggregating, storing, and gating __content__ and also for providing a programmatic API that 3rd parties can use to access the data.

## Content Gateway API

The API module for [Content Gateway](#content-gateway). It contains a _GraphQL_ API that can be used by 3rd parties to access the data stored in [CG](#cg) and a _REST_ API for manipulating it.


## Content Gateway Loader

This module is responsible for _loading_ the data from external data sources into [CGA](#cga).

The API module for [Content Gateway](#content-gateway)


## DTO

A DTO (Data Transfer Object) is an object we use to transfer *data* through the [edges](#edge) of the application.


## Edge

Whenever you see *edge(s)* being mentioned it means the boundaries of the application. This is usually represented by an API.
The data structures that pass through the edges are represented by [DTO](#dto)s.