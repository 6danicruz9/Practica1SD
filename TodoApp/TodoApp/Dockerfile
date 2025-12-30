FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build 
WORKDIR /TodoApp 
# Copy todo y restaurar dependencias
COPY . ./ 
# Restore as distinct layers 
RUN dotnet restore ./TodoApp.Client/TodoApp.Client.csproj

# Publicar version Release
# Run donet build
RUN dotnet publish ./TodoApp.Client/TodoApp.Client.csproj -c Release -o /app/publish 

# Build runtime image
#Etapa final: usar nginx para servir archivos estáticos 
FROM nginx:alpine AS final
WORKDIR /usr/share/nginx/html

# Copiar solo la salida de wwwroot
COPY --from=build /app/publish/wwwroot .   
COPY nginx/nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
EXPOSE 443