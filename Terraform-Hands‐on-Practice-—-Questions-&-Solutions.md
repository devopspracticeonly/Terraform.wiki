Open
Open
[Docker Practice problem and solutions](https://github.com/devopspracticeonly/docker/issues/2#top)
#2
Description
@[devopspracticeonly](https://github.com/devopspracticeonly)
devopspracticeonly
opened [on Aug 12](https://github.com/devopspracticeonly/docker/issues/2#issue-5127150027)
Owner
🐳 Docker Hands-on Practice — Questions & Solutions
Level: Basic → Intermediate
Focus: Containers, Images, Networking, Resources, Logs, Debugging & File Management

🔹 1. Create and Run a Container
Question: Run an Ubuntu container in interactive mode.

Solution:

docker run -it ubuntu bash
🔹 2. List Running Containers
Question: Display all currently running containers.

Solution:

docker ps
🔹 3. List All Containers
Question: Display all containers, including stopped containers.

Solution:

docker ps -a
🔹 4. Stop a Running Container
Question: Stop a container named web.

Solution:

docker stop web
🔹 5. Start a Stopped Container
Question: Start the web container.

Solution:

docker start web
🔹 6. Restart a Container
Question: Restart the web container.

Solution:

docker restart web
🔹 7. Rename a Container
Question: Rename the container web to nginx-web.

Solution:

docker rename web nginx-web
🔹 8. Delete a Stopped Container
Question: Delete the container nginx-web.

Solution:

docker rm nginx-web
🔹 9. Force Delete a Running Container
Question: Delete a running container named web.

Solution:

docker rm -f web
🔹 10. Access a Running Container
Question: Open a shell inside a running Ubuntu container.

Solution:

docker exec -it <container_name> bash
🔹 11. View Container Logs
Question: Display logs of the web container.

Solution:

docker logs web
🔹 12. Follow Live Logs
Question: View container logs continuously.

Solution:

docker logs -f web
🔹 13. Inspect a Container
Question: Display detailed information about the web container.

Solution:

docker inspect web
🔹 14. Check Resource Usage
Question: View CPU and memory usage of all running containers.

Solution:

docker stats
🔹 15. Limit Container Memory
Question: Run an Ubuntu container with a memory limit of 512 MB.

Solution:

docker run -it --memory=512m ubuntu bash
🔹 16. Limit Container CPU
Question: Run a container using a maximum of one CPU.

Solution:

docker run -it --cpus="1" ubuntu bash
🔹 17. Run Container in Background
Question: Run an Nginx container in detached mode.

Solution:

docker run -d --name web nginx
Verify:

docker ps
🔹 18. Port Mapping
Question: Run Nginx and expose container port 80 as host port 8080.

Solution:

docker run -d -p 8080:80 nginx
Access:

http://<server-ip>:8080
🔹 19. Troubleshoot a Restarting Container
Question: A container keeps restarting. What commands would you use to troubleshoot it?

Solution:

Check container status:

docker ps -a
Check logs:

docker logs <container_name>
Inspect the container:

docker inspect <container_name>
Check Docker events:

docker events
🔹 20. Remove All Stopped Containers
Question: Delete all stopped containers.

Solution:

docker container prune
⚠️ This permanently removes all stopped containers.

🖼️ Docker Images
🔹 21. Pull an Image
Question: Download the latest Ubuntu image.

Solution:

docker pull ubuntu
🔹 22. List Images
Question: Display all downloaded Docker images.

Solution:

docker images
🔹 23. Remove an Image
Question: Delete the Ubuntu image.

Solution:

docker rmi ubuntu
📁 Docker File Operations
🔹 24. Copy File into Container
Question: Copy test.txt into /tmp inside the web container.

Solution:

docker cp test.txt web:/tmp/
🔹 25. Copy File from Container
Question: Copy /etc/hosts from the web container to the current directory.

Solution:

docker cp web:/etc/hosts .
⚡ Quick Docker Interview Revision
Task | Command -- | -- Run container | docker run Run interactively | docker run -it Run in background | docker run -d List running containers | docker ps List all containers | docker ps -a Stop container | docker stop Start container | docker start Restart container | docker restart Delete container | docker rm Force delete | docker rm -f Rename container | docker rename Execute command | docker exec -it View logs | docker logs Follow logs | docker logs -f Inspect container | docker inspect Resource usage | docker stats List images | docker images Pull image | docker pull Remove image | docker rmi Copy files | docker cp Remove stopped containers | docker container prune
🎯 Recommended Docker Practice Order
1. Containers
      ↓
2. Images
      ↓
3. Dockerfile
      ↓
4. Port Mapping
      ↓
5. Volumes
      ↓
6. Networks
      ↓
7. Environment Variables
      ↓
8. Resource Limits
      ↓
9. Logs & Troubleshooting
      ↓
10. Docker Compose
      ↓
11. Docker + Jenkins/GitHub Actions
      ↓
12. Docker + Kubernetes
This set covers the core Docker commands commonly used in DevOps interviews and day-to-day container operations.

Activity
Add a comment
new Comment
Markdown input: edit mode selected.
Write
Preview
Use Markdown to format your comment

Metadata
Assignees
No one - 
Labels
No labels
Projects
No projects
Milestone
No milestone
Relationships
None yet
Development
 for this issue or link a pull request.
NotificationsCustomize
You're receiving notifications because you're subscribed to this thread.

Participants
@devopspracticeonly
Issue actions
Footer
© 2026 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Doc](https://docs.github.com/)