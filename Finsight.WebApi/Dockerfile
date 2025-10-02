# syntax=docker/dockerfile:1.7

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src

# Copy solution and project files
COPY Finsight.sln ./
COPY Finsight.WebApi/Finsight.WebApi.csproj Finsight.WebApi/
COPY Finsight.Core/Finsight.Core.csproj Finsight.Core/
COPY Finsight.Contract/Finsight.Contract.csproj Finsight.Contract/

RUN dotnet restore Finsight.WebApi/Finsight.WebApi.csproj


ARG configuration=Release
# Copy the remaining source code and publish
COPY . .
RUN dotnet publish Finsight.WebApi/Finsight.WebApi.csproj -c $configuration -o /app/publish /p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS final
WORKDIR /app

# Copy published output
COPY --from=build /app/publish ./

# Prepare storage for order documents and configure environment
RUN mkdir -p /app/OrderDocuments

ENV OrderDocuments__Path=/app/OrderDocuments \
    ASPNETCORE_URLS=http://+:8080

EXPOSE 8080

ENTRYPOINT ["dotnet", "Finsight.WebApi.dll"]
