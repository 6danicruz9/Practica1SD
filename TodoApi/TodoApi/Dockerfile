FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build 
WORKDIR /TodoApi 
# Copy everything 
COPY . ./ 
# Restore as distinct layers 
RUN dotnet restore ./TodoApi.csproj
# Build and publish a release 
RUN dotnet publish -o out 
# Build runtime image 
FROM mcr.microsoft.com/dotnet/aspnet:9.0 
WORKDIR /TodoApi 
COPY --from=build /TodoApi/out . 
ENTRYPOINT ["dotnet", "TodoApi.dll"] 

EXPOSE 8080
