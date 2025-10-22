#use a python base image
FROM python:3.9-slim
#start working in the /app directory 
WORKDIR /app 
#send the content in the external pc's directory
COPY . .  
#install framework for web development
RUN pip install flask 
#we´re going to be using port 5000 for communication
EXPOSE 5000 
#we run the app.py file "python app.py"
CMD ["python", "app.py"] 