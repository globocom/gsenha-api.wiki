# Welcome to the gsenha-api wiki!

## Introduction

GSenha-API is a password manager, but not an usual one. Its architecture was designed to avoid information leakage in the case of a compromise. It is possible to store a password and share it among a group of users in a secure way, and also store a personal password, just for yourself. Storing a personal password is just like using another well-known password manager like KeePass, PasswordSafe, Password Gorilla and others. The goal in GSenha is to be able to store a password and allow other users to have access to it in a secure way, without backdoors and no shared secret keys. This is done with asymmetric cryptography (private and public keys).

## General Documentation

* [Architeture](architeture)
* [How to deploy](deploy)
* [Understand gsenha logs](logs)
* [Generating keys](user-keys)

## API Documentation

* [API Concepts - Errors and JSON format](api-concepts)
* [GET /healthcheck](routes-get-healthcheck): Healthcheck
* [POST /add/user](routes-post-add-user): Add a user
* [POST /login](routes-post-login): Login
* [POST /add/password/personal](routes-post-add-password-personal): Add a personal password
* [POST /add/password/shared](routes-post-add-password-shared): Add a shared password
* [POST /add/password/personal/external](routes-post-password-personal-external): Add a password to another user
* [POST /add/password/shared/external](routes-post-password-shared-external): Add a password to another group
* [GET /get/passwords](routes-get-get-passwords): Get all passwords
* [GET /get/groups](routes-get-get-groups): Get all groups
* [GET /get/mygroups](routes-get-get-mygroups): Get your groups
* [GET /get/folders](routes-get-get-folders): Get your folders
* [GET /get/tree](routes-get-get-tree): Get your directory tree
* [POST /unlock](routes-post-unlock): Unlock shared passwords to a new user - part 1
* [POST /unlocking](routes-post-unlocking): Unlock shared passwords to a new user - part 2
* [POST /add/folder](routes-post-add-folder): Add a folder
* [POST /delete/folder](routes-post-delete-folder): Delete a folder
* [POST /update/password](routes-post-update-password): Update a password
* [DELETE /delete/password/:idPassword](routes-delete-delete-password-idPassword): Delete a password
* [POST /search/password](routes-post-search-password): Get a specific password
