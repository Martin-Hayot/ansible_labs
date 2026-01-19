FROM alpine:latest

# Installer nginx, curl et client MySQL
RUN apk add --no-cache nginx curl mariadb-client

# Créer un utilisateur non-root
RUN adduser -D webuser

# Créer le répertoire html s'il n'existe pas et donner les permissions
RUN mkdir -p /usr/share/nginx/html && \
    chown -R webuser:webuser /var/lib/nginx /usr/share/nginx/html

# Copier la configuration nginx et le site statique
COPY ./nginx.conf /etc/nginx/nginx.conf
COPY ./index.html /usr/share/nginx/html/index.html

# Passer en utilisateur non-root
USER webuser

# Lancer nginx au premier plan
CMD ["nginx", "-g", "daemon off;"]
