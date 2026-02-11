#use official node.js image
FROM node:22
#set working directry
WORKDIR /usr/src/app
# Copy package.json and install dependenices
COPY package*.json ./
RUN npm install


# Application Code
COPY . .

# EXPOSE port
EXPOSE 3000
CMD ["npm" , "start"]