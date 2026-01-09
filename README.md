# Hash Table ADT – Student Record System

A custom **HashTable Abstract Data Type (ADT)** implemented in Java using **separate chaining** for collision resolution. The project demonstrates both theoretical foundations and real-world application through an efficient **Student Record Management System**.

## Features

* Generic `HashTable<K, V>` implementation
* Separate chaining with linked lists for collision handling
* Dynamic resizing based on load factor (0.75)
* O(1) average-case insert, lookup, and delete
* Robust handling of edge cases (null keys, collisions)
* CSV-based bulk data loading
* Extensive JUnit testing and stress testing (up to 1M records)

## Use Case

Designed to model a **student database**, mapping unique student codes to student records for fast retrieval, insertion, and deletion—mirroring real-world academic administration systems.

## Core Operations

* `put(K key, V value)` – Insert or update records
* `get(K key)` – Retrieve records
* `remove(K key)` – Delete records
* Automatic resizing to maintain performance

## Testing & Performance

* Unit tests for correctness and edge cases
* Stress tests with large datasets
* Verified scalability and robustness under heavy load

## Technologies

* Java
* JUnit
* CSV integration

## Notes

This project emphasizes data structure design, algorithmic efficiency, and clean abstraction. It serves as both an educational reference and a practical prototype.
* Make a **shorter README** for recruiters
* Tailor it for **university submission vs GitHub portfolio**
