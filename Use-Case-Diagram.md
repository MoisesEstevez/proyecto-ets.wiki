This is the use case diagram of our application, it contains a description of the possible actions of the users within the application.

![](https://github.com/MoisesEstevez/proyecto-ets/blob/main/img/DiagramarestauranteIngles.png)

# Actors Specification

This document specifies the different actors involved in the proposed solution.

## Customer

| Actor | Customer |
| --- | --- |
| Description | Client of the application |
| Characteristics |  |
| Relations |  |
| References | Sing up, Sing in, Edit profile, Place order, Online payment (Credit card, Bizum, Paypal), Pay in restaurant   |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Waiter

| Actor | Waiter |
| --- | --- |
| Description | In charge of taking orders in the restaurant |
| Characteristics |  |
| Relations |  |
| References | Sing in, Place order  |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Chef

| Actor | Chef |
| --- | --- |
| Description | Responsible for cooking and receiving orders |
| Characteristics |  |
| Relations |  |
| References | Receive order |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Administrator

| Actor | Administrator |
| --- | --- |
| Description | Administrator in charge of managing users |
| Characteristics |  |
| Relations |  |
| References | Manage users, Unsubscribe, Register  |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

# Use Case Specification

## Sing up

| Use Case | Registrarse |
| --- | --- |
| Actor | Customer |
| Description | The customer can register in the application |
| Basic flux | The customer registers if not already registered. |
| Pre-conditions | Not registered |
| Post-conditions |  |
| Requirements | Not registered |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Sign in

| Use Case | Sign in |
| --- | --- |
| Actor | Customer |
| Description | The customer will be able to log in to the application|
| Basic flux | After having previously registered you will log in to the application. |
| Pre-conditions | Be registereds |
| Post-conditions |  |
| Requirements | Be registered |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Edit profile

| Use Case | Edit profile |
| --- | --- |
| Actor | Customer |
| Description | The customer can make changes to the user's profile data. |
| Basic flux | After logging in, the customer can make changes to his profile data. |
| Pre-conditions | Be logged in |
| Post-conditions |  |
| Requirements | Be logged in |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Place order
| Use Case | Place order |
| --- | --- |
| Actor | Customer |
| Description | Customers can place an order at the restaurant of their choice |
| Basic flux | After logging in, the customer can place an order and then pay for it. |
| Pre-conditions | Be logged in |
| Post-conditions | Make payment |
| Requirements | Be logged in |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Online payment

| Use Case | Online payment |
| --- | --- |
| Actor | Customer |
| Description | After placing the order, the customer can make the payment online. |
| Basic flux | Once you have placed your order, select whether you want to pay online or at the restaurant. |
| Pre-conditions | Have placed an order |
| Post-conditions | Select payment method |
| Requirements | Have placed an order |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Pay in restaurant

| Use Case | Pay in restaurant |
| --- | --- |
| Actor | Customer |
| Description | After placing the order, the customer can make the payment at the restaurant. |
| Basic flux | Once you have placed your order, select whether you want to pay online or at the restaurant. |
| Pre-conditions | Have placed an order |
| Post-conditions |  |
| Requirements |  Have placed an order and are logged in |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |


## Sign in

| Use Case | Sign in |
| --- | --- |
| Actor | Waiter |
| Description | The waiter will be able to log in to the application |
| Basic flux | After having previously registered, you will log in to the application |
| Pre-conditions | Have been registered |
| Post-conditions |  |
| Requirements | Have been registered |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Place order

| Use Case | Place order |
| --- | --- |
| Actor | Waiter |
| Description | The waiter can take an order in the restaurant of the customer's choice |
| Basic flux | After logging in, the waiter will be able to place orders for his customers in the restaurant |
| Pre-conditions | Be logged in |
| Post-conditions |  |
| Requirements | Be logged in |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Manage users

| Use Case | Manage users |
| --- | --- |
| Actor | Administrator |
| Description | The administrator is in charge of managing both new users and those who wish to unsubscribe |
| Basic flux | The manager shall register the employees of the restaurant or terminate their employment |
| Pre-conditions |  |
| Post-conditions |  |
| Requirements |  |
| Notes |  |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |

## Unsubscribe

| Use Case | Unsubscribe |
| --- | --- |
| Actor | Administrator |
| Description | It will deregister users |
| Basic flux | It will deregister users |
| Pre-conditions | The user must have been registered |
| Post-conditions |  |
| Requirements | The user must have been registered |
| Notes | |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |


## Register

| Use Case | Register |
| --- | --- |
| Actor | Administrator |
| Description | It will register users |
| Basic flux | It will register users |
| Pre-conditions |  |
| Post-conditions |  |
| Requirements |  |
| Notes | |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |


## Receive order

| Use Case | Receive order |
| --- | --- |
| Actor | Chef |
| Description | The chef will receive orders from both waiters and customers online. |
| Basic flux | The chef will receive the orders |
| Pre-conditions |  |
| Post-conditions |  |
| Requirements |  |
| Notes | |
| Author | Pablo Rodríguez de la Sierra García |
| Date | 26/04/2022 |
