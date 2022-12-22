# Overview

Before starting verify you have all required tools installed and configured.

## Tools

- [SignalR](https://dotnet.microsoft.com/apps/aspnet/real-time)
- [MongoDB](https://www.mongodb.com/)
- [Redis](https://redis.io/)
- [AWS Lambda](https://aws.amazon.com/lambda/)
- [AWS S3 Storage](https://aws.amazon.com/s3/storage-classes/)
- [Dynamo DB](https://aws.amazon.com/dynamodb/)

## Environment

- [.NET Core SDK v3.1](https://dotnet.microsoft.com/download)
- [AWS SDK](https://aws.amazon.com/sdk-for-net/)

## Machine setup

Install this tools for better developing experience:

- [.Net CLI](https://learn.microsoft.com/)

## Run develop

- Start all required services. Run ``[WebAdvertisements.AdvertApi](https://github.com/NazarPolevyi/Squad/tree/master/WebAdvertisements.AdvertApi.Models)``
- Run API server in ``VisualStudio`` or with console ``dotnet run --project PostOffice.API``
- Run SmsSender service in ``VisualStudio`` or with console ``func start``
- Run Angular server with console ``npm run start``