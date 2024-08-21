Overview

After i’m learning about Go/Golang programming language recently time, i decide to write this article and about to share what i’ve learn. This time I would like to share about how to build simple and scalable RESTFUL API in Go using Gin Gonic framework, so yeah, let’s begin.

Prerequisites

Install Go Programming in your OS
Understand Basic Go language
Familiar about RESTFUL API and JSON
What and Why Use Gin Gonic

Gin Gonic is an HTTP framework, lightweight, and one of the most famous Golang web frameworks. Gin is a high-performance HTTP request router and claims to be 40 times faster than Martini, a similiar framework in Go. You can see detail about benchmark here: https://github.com/gin-gonic/gin/blob/master/BENCHMARKS.md.

Implementation

Setup Project and Dependencies

Start with initialization project with Go Module, and use it for management dependency, execute this command in GOPATH workspace.

go mod init
Create a Makefile for configuration, installing dependencies and create file directory for setup project

init-dependency:
 go get -u github.com/antonfisher/nested-logrus-formatter
 go get -u github.com/gin-gonic/gin
 go get -u golang.org/x/crypto
 go get -u gorm.io/gorm
 go get -u gorm.io/driver/postgres
 go get -u github.com/sirupsen/logrus
 go get -u github.com/joho/godotenv
And run command this for download and add dependencies to go.mod,

make init-dependency
and then the folder structure it looks like this.

Folder structure for this RESTFUL API project
The configuration of .env file.

PORT=8080
# Application
APPLICATION_NAME=simple-restful-api

# Database
DB_DSN="host=localhost user=root password=root dbname=gin-gonic-api port=5432"

# Logging
LOG_LEVEL=DEBUG
Init Logger with golang logrus to make easy for us to trace error or anything happen in our application.

package config

import (
 nested "github.com/antonfisher/nested-logrus-formatter"
 "github.com/joho/godotenv"
 log "github.com/sirupsen/logrus"
 "os"
)

func InitLog() {

 log.SetLevel(getLoggerLevel(os.Getenv("LOG_LEVEL")))
 log.SetReportCaller(true)
 log.SetFormatter(&nested.Formatter{
  HideKeys:        true,
  FieldsOrder:     []string{"component", "category"},
  TimestampFormat: "2006-01-02 15:04:05",
  ShowFullLevel:   true,
  CallerFirst:     true,
 })

}

func getLoggerLevel(value string) log.Level {
 switch value {
 case "DEBUG":
  return log.DebugLevel
 case "TRACE":
  return log.TraceLevel
 default:
  return log.InfoLevel
 }
}
In the code above, set log level to DEBUG (following what you set in .env), and implement a nested formatter for more readable logs.

Setup connection to database

Setup for connection to database (postgresql), Here we use GORM driver for connecting to database, and it supports the databases MySQL, PostgreSQL, SQLite, SQL Server or you can check the details here: https://gorm.io/docs/connecting_to_the_database.html.

package config

import (
 "gorm.io/driver/postgres"
 "gorm.io/gorm"
 "log"
 "os"
)

func ConnectToDB() *gorm.DB {
 var err error
 dsn := os.Getenv("DB_DSN")

 db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
 if err != nil {
  log.Fatal("Error connecting to database. Error: ", err)
 }

 return db
}
Define Constant

Define constants for common and reusable strings, especially when returning string as a response key or message on JSON.

package constant

type ResponseStatus int
type Headers int
type General int

// Constant Api
const (
   Success ResponseStatus = iota + 1
   DataNotFound
   UnknownError
   InvalidRequest
   Unauthorized
)

func (r ResponseStatus) GetResponseStatus() string {
   return [...]string{"SUCCESS", "DATA_NOT_FOUND", "UNKNOWN_ERROR", "INVALID_REQUEST", "UNAUTHORIZED"}[r-1]
}

func (r ResponseStatus) GetResponseMessage() string {
   return [...]string{"Success", "Data Not Found", "Unknown Error", "Invalid Request", "Unauthorized"}[r-1]
}
Define Model or DAO with GORM and DTO

package dao

import (
 "gorm.io/gorm"
 "time"
)

type BaseModel struct {
 CreatedAt time.Time      `gorm:"->:false;column:created_at" json:"-"`
 UpdatedAt time.Time      `gorm:"->:false;column:updated_at" json:"-"`
 DeletedAt gorm.DeletedAt `gorm:"->:false;column:deleted_at" json:"-"`
}

type Role struct {
 ID   int    `gorm:"column:id; primary_key; not null" json:"id"`
 Role string `gorm:"column:role" json:"role"`
 BaseModel
}

type User struct {
 ID       int    `gorm:"column:id; primary_key; not null" json:"id"`
 Name     string `gorm:"column:name" json:"name"`
 Email    string `gorm:"column:email" json:"email"`
 Password string `gorm:"column:password;->:false" json:"-"`
 Status   int    `gorm:"column:status" json:"status"`
 RoleID   int    `gorm:"column:role_id;not null" json:"role_id"`
 Role     Role   `gorm:"foreignKey:RoleID;references:ID" json:"role"`
 BaseModel
}
column->:false : disabled read from db
json:”-” : ignore a field

So, in this API we just put a simple data structure between user and role. And then the DTO looks like

package dto

type ApiResponse[T any] struct {
 ResponseKey     string `json:"response_key"`
 ResponseMessage string `json:"response_message"`
 Data            T      `json:"data"`
}
Util For Build API Response

API response will be good if had a consistent data structure, it would be easier for Front End or anyone who consumes. So, implement util for build response each endpoint API.

package pkg

import (
 "gin-gonic-api/app/constant"
 "gin-gonic-api/app/domain/dto"
)

func Null() interface{} {
 return nil
}

func BuildResponse[T any](responseStatus constant.ResponseStatus, data T) dto.ApiResponse[T] {
 return BuildResponse_(responseStatus.GetResponseStatus(), responseStatus.GetResponseMessage(), data)
}

func BuildResponse_[T any](status string, message string, data T) dto.ApiResponse[T] {
 return dto.ApiResponse[T]{
  ResponseKey:     status,
  ResponseMessage: message,
  Data:            data,
 }
}
Add Custom Error and Error Handler

Build common function for handling error conditions in Go Appilcation.

package pkg

import (
 "errors"
 "fmt"
 "gin-gonic-api/app/constant"
)

func PanicException_(key string, message string) {
 err := errors.New(message)
 err = fmt.Errorf("%s: %w", key, err)
 if err != nil {
  panic(err)
 }
}

func PanicException(responseKey constant.ResponseStatus) {
 PanicException_(responseKey.GetResponseStatus(), responseKey.GetResponseMessage())
}

func PanicHandler(c *gin.Context) {
 if err := recover(); err != nil {
  str := fmt.Sprint(err)
  strArr := strings.Split(str, ":")

  key := strArr[0]
  msg := strings.Trim(strArr[1], " ")

  switch key {
  case
   constant.DataNotFound.GetResponseStatus():
   c.JSON(http.StatusBadRequest, BuildResponse_(key, msg, Null()))
   c.Abort()
  case
   constant.Unauthorized.GetResponseStatus():
   c.JSON(http.StatusUnauthorized, BuildResponse_(key, msg, Null()))
   c.Abort()
  default:
   c.JSON(http.StatusInternalServerError, BuildResponse_(key, msg, Null()))
   c.Abort()
  }
 }
}
Defining error with errors.New(message) and fmt.Errorf with %w will be useful for wrap error, it also can add context about the lineage of an error and the function name. And the handler will be recover our program, then split the error message to construct into a response key and message, then returning to JSON.

Implement Route, Hanlder/Controller, Service and Repository

Initialize a Gin default router.

package router

import (
 "gin-gonic-api/config"
 "github.com/gin-gonic/gin"
)

func Init(init *config.Initialization) *gin.Engine {

 router := gin.New()
 router.Use(gin.Logger())
 router.Use(gin.Recovery())

 api := router.Group("/api")
 {
  user := api.Group("/user")
  user.GET("", init.UserCtrl.GetAllUserData)
  user.POST("", init.UserCtrl.AddUserData)
  user.GET("/:userID", init.UserCtrl.GetUserById)
  user.PUT("/:userID", init.UserCtrl.UpdateUserData)
  user.DELETE("/:userID", init.UserCtrl.DeleteUser)
 }

 return router
}
To define a router we need two parameters, the endpoint url and handler/controller which use. In above code the endpoint was grouping two times with /api and /user, it’s just like grouping the entire endpoint in it and add prefix.

Handle every request that comes from route with controller, that we assign before it in router and continue it to service who handles business logic.

Init function will be used when injecting the struct that depends on it, in google wire it’s called injector, and in OOP programming usually called constructor function.

package controller

import (
 "gin-gonic-api/app/service"
 "github.com/gin-gonic/gin"
)

type UserController interface {
 GetAllUserData(c *gin.Context)
 AddUserData(c *gin.Context)
 GetUserById(c *gin.Context)
 UpdateUserData(c *gin.Context)
 DeleteUser(c *gin.Context)
}

type UserControllerImpl struct {
 svc service.UserService
}

func (u UserControllerImpl) GetAllUserData(c *gin.Context) {
 u.svc.GetAllUser(c)
}

func (u UserControllerImpl) AddUserData(c *gin.Context) {
 u.svc.AddUserData(c)
}

func (u UserControllerImpl) GetUserById(c *gin.Context) {
 u.svc.GetUserById(c)
}

func (u UserControllerImpl) UpdateUserData(c *gin.Context) {
 u.svc.UpdateUserData(c)
}

func (u UserControllerImpl) DeleteUser(c *gin.Context) {
 u.svc.DeleteUser(c)
}

func UserControllerInit(userService service.UserService) *UserControllerImpl {
 return &UserControllerImpl{
  svc: userService,
 }
}
Like i’m mentioned before, a service package is a place where we handle the business logic in an application. It’s just like an orchestrator in our program, like querying data to a database, mapping requests, and handling errors.

package service

import (
   "gin-gonic-api/app/constant"
   "gin-gonic-api/app/domain/dao"
   "gin-gonic-api/app/pkg"
   "gin-gonic-api/app/repository"
   "github.com/gin-gonic/gin"
   log "github.com/sirupsen/logrus"
   "golang.org/x/crypto/bcrypt"
   "net/http"
   "strconv"
)

type UserService interface {
   GetAllUser(c *gin.Context)
   GetUserById(c *gin.Context)
   AddUserData(c *gin.Context)
   UpdateUserData(c *gin.Context)
   DeleteUser(c *gin.Context)
}

type UserServiceImpl struct {
   userRepository repository.UserRepository
}

func (u UserServiceImpl) UpdateUserData(c *gin.Context) {
   defer pkg.PanicHandler(c)

   log.Info("start to execute program update user data by id")
   userID, _ := strconv.Atoi(c.Param("userID"))

   var request dao.User
   if err := c.ShouldBindJSON(&request); err != nil {
      log.Error("Happened error when mapping request from FE. Error", err)
      pkg.PanicException(constant.InvalidRequest)
   }

   data, err := u.userRepository.FindUserById(userID)
   if err != nil {
      log.Error("Happened error when get data from database. Error", err)
      pkg.PanicException(constant.DataNotFound)
   }

   data.RoleID = request.RoleID
   data.Email = request.Email
   data.Name = request.Password
   data.Status = request.Status
   u.userRepository.Save(&data)

   if err != nil {
      log.Error("Happened error when updating data to database. Error", err)
      pkg.PanicException(constant.UnknownError)
   }

   c.JSON(http.StatusOK, pkg.BuildResponse(constant.Success, data))
}

func (u UserServiceImpl) GetUserById(c *gin.Context) {
   defer pkg.PanicHandler(c)

   log.Info("start to execute program get user by id")
   userID, _ := strconv.Atoi(c.Param("userID"))

   data, err := u.userRepository.FindUserById(userID)
   if err != nil {
      log.Error("Happened error when get data from database. Error", err)
      pkg.PanicException(constant.DataNotFound)
   }

   c.JSON(http.StatusOK, pkg.BuildResponse(constant.Success, data))
}

func (u UserServiceImpl) AddUserData(c *gin.Context) {
   defer pkg.PanicHandler(c)

   log.Info("start to execute program add data user")
   var request dao.User
   if err := c.ShouldBindJSON(&request); err != nil {
      log.Error("Happened error when mapping request from FE. Error", err)
      pkg.PanicException(constant.InvalidRequest)
   }

   hash, _ := bcrypt.GenerateFromPassword([]byte(request.Password), 15)
   request.Password = string(hash)

   data, err := u.userRepository.Save(&request)
   if err != nil {
      log.Error("Happened error when saving data to database. Error", err)
      pkg.PanicException(constant.UnknownError)
   }

   c.JSON(http.StatusOK, pkg.BuildResponse(constant.Success, data))
}

func (u UserServiceImpl) GetAllUser(c *gin.Context) {
   defer pkg.PanicHandler(c)

   log.Info("start to execute get all data user")

   data, err := u.userRepository.FindAllUser()
   if err != nil {
      log.Error("Happened Error when find all user data. Error: ", err)
      pkg.PanicException(constant.UnknownError)
   }

   c.JSON(http.StatusOK, pkg.BuildResponse(constant.Success, data))
}

func (u UserServiceImpl) DeleteUser(c *gin.Context) {
   defer pkg.PanicHandler(c)

   log.Info("start to execute delete data user by id")
   userID, _ := strconv.Atoi(c.Param("userID"))

   err := u.userRepository.DeleteUserById(userID)
   if err != nil {
      log.Error("Happened Error when try delete data user from DB. Error:", err)
      pkg.PanicException(constant.UnknownError)
   }

   c.JSON(http.StatusOK, pkg.BuildResponse(constant.Success, pkg.Null()))
}

func UserServiceInit(userRepository repository.UserRepository) *UserServiceImpl {
   return &UserServiceImpl{
      userRepository: userRepository,
   }
}
The service have 5 method to implement

GetAllUser(c *gin.Context) to get all data user
GetUserById(c *gin.Context) to get one data user by their id
AddUserData(c *gin.Context) to create new data user
UpdateUserData(c *gin.Context) to update existing data user
DeleteUser(c *gin.Context) to delete data user by their id

In our service we’re not directly communicate with database, we communicate through repository, so the service depend on repository component

package repository

import (
 "gin-gonic-api/app/domain/dao"
 log "github.com/sirupsen/logrus"
 "gorm.io/gorm"
)

type UserRepository interface {
 FindAllUser() ([]dao.User, error)
 FindUserById(id int) (dao.User, error)
 Save(user *dao.User) (dao.User, error)
 DeleteUserById(id int) error
}

type UserRepositoryImpl struct {
 db *gorm.DB
}

func (u UserRepositoryImpl) FindAllUser() ([]dao.User, error) {
 var users []dao.User

 var err = u.db.Preload("Role").Find(&users).Error
 if err != nil {
  log.Error("Got an error finding all couples. Error: ", err)
  return nil, err
 }

 return users, nil
}

func (u UserRepositoryImpl) FindUserById(id int) (dao.User, error) {
 user := dao.User{
  ID: id,
 }
 err := u.db.Preload("Role").First(&user).Error
 if err != nil {
  log.Error("Got and error when find user by id. Error: ", err)
  return dao.User{}, err
 }
 return user, nil
}

func (u UserRepositoryImpl) Save(user *dao.User) (dao.User, error) {
 var err = u.db.Save(user).Error
 if err != nil {
  log.Error("Got an error when save user. Error: ", err)
  return dao.User{}, err
 }
 return *user, nil
}

func (u UserRepositoryImpl) DeleteUserById(id int) error {
 err := u.db.Delete(&dao.User{}, id).Error
 if err != nil {
  log.Error("Got an error when delete user. Error: ", err)
  return err
 }
 return nil
}

func UserRepositoryInit(db *gorm.DB) *UserRepositoryImpl {
 db.AutoMigrate(&dao.User{})
 return &UserRepositoryImpl{
  db: db,
 }
}
Every action that communicates to a database we’re using GORM and also as ORM. In Init function repository package we added action to migrate Model/DAO into table in database.

Produce Initializing Each Component Using Google Wire

It would be a trouble if we inject each component manually in Go, especially when our program becomes bigger and complex. In this case we’re using google wire library to handle dependency injection in our components.

init.go

package config

import (
   "gin-gonic-api/app/controller"
   "gin-gonic-api/app/repository"
   "gin-gonic-api/app/service"
)

type Initialization struct {
   userRepo repository.UserRepository
   userSvc  service.UserService
   UserCtrl controller.UserController
   RoleRepo repository.RoleRepository
}

func NewInitialization(userRepo repository.UserRepository,
   userService service.UserService,
   userCtrl controller.UserController,
   roleRepo repository.RoleRepository) *Initialization {
   return &Initialization{
      userRepo: userRepo,
      userSvc:  userService,
      UserCtrl: userCtrl,
      RoleRepo: roleRepo,
   }
}
injector.go

// go:build wireinject
//go:build wireinject
// +build wireinject

package config

import (
 "gin-gonic-api/app/controller"
 "gin-gonic-api/app/repository"
 "gin-gonic-api/app/service"
 "github.com/google/wire"
)

var db = wire.NewSet(ConnectToDB)

var userServiceSet = wire.NewSet(service.UserServiceInit,
 wire.Bind(new(service.UserService), new(*service.UserServiceImpl)),
)

var userRepoSet = wire.NewSet(repository.UserRepositoryInit,
 wire.Bind(new(repository.UserRepository), new(*repository.UserRepositoryImpl)),
)

var userCtrlSet = wire.NewSet(controller.UserControllerInit,
 wire.Bind(new(controller.UserController), new(*controller.UserControllerImpl)),
)

var roleRepoSet = wire.NewSet(repository.RoleRepositoryInit,
 wire.Bind(new(repository.RoleRepository), new(*repository.RoleRepositoryImpl)),
)

func Init() *Initialization {
 wire.Build(NewInitialization, db, userCtrlSet, userServiceSet, userRepoSet, roleRepoSet)
 return nil
}
Don’t forget to add tag //go:build wireinject and //+build wireinject in file, it’s be read by google wire when generating. And run command below, then it will be generate file named wire_gen.go

 wire gen gin-gonic-api/config
the main.go file will be like this

package main

import (
 "gin-gonic-api/app/router"
 "gin-gonic-api/config"
 "github.com/joho/godotenv"
 "os"
)

func init() {
 godotenv.Load()
 config.InitLog()
}

func main() {
 port := os.Getenv("PORT")

 init := config.Init()
 app := router.Init(init)

 app.Run(":" + port)
}
Testing The API

Note: initialize role data in database, cause user data belonging to role table

execute this sql :
INSERT INTO roles(id, “role”, created_at, updated_at, deleted_at)
VALUES
(1, ‘ADMIN’, current_timestamp, null, null),
(2, ‘USER’, current_timestamp, null, null)

Next we will test the endpoint that we just created, you can test it with Curl or any API Platform like Postman, Insomnia and etc.

First we will test endpoint to get all data users

curl --location --request GET 'http://localhost:8080/api/user'
The response should look like this

{
    "response_key": "SUCCESS",
    "response_message": "Success",
    "data": [
        {
            "id": 2,
            "name": "wayne",
            "email": "wayne@mail.ic",
            "status": 0,
            "role": {
                "id": 1,
                "role": "ADMIN"
            }
        },
        {
            "id": 3,
            "name": "wayne",
            "email": "wayne@mail.ic",
            "status": 0,
            "role": {
                "id": 1,
                "role": "ADMIN"
            }
        }
    ]
}
Then, let’s try endpoint to create data users with POST method.

curl --location --request POST 'http://localhost:8080/api/user' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "wayne",
    "email": "wayne@mail.id",
    "password": "plain_password",
    "role_id": 1
}'
Then the response should be like this

{
    "response_key": "SUCCESS",
    "response_message": "Success",
    "data": {
        "id": 8,
        "name": "wayne",
        "email": "wayne@mail.id",
        "status": 0,
        "role_id": 1
    }
}
And the rest endpoints like update, delete, you can test it by yourself.

Conslusion

May it’s just simple and there’s more great stack than these, but i hope you can learn and understand how to build scalable restful API with golang and gin-gonic framework. There’s a lot of improvement if you wanna do, like add Authentication, JWT Authorizatioin, Unit Test and whatever, what makes the code solid.
