### **1. Что такое Jenkins и для чего он используется?**

**Ответ:**  
Jenkins — это **open-source-система для автоматизации CI/CD**. Он позволяет:

- Собирать, тестировать и развертывать код.
    
- Интегрироваться с Git, Docker, Kubernetes и другими инструментами.
    
- Запускать задачи по расписанию или при изменении кода.
    

---

---

### **3. Что такое Jenkins Pipeline?**

**Ответ:**  
Это **кодовая конфигурация** пайплайна (на языке Groovy), которая описывает этапы CI/CD.  

---

### **4. Чем Declarative Pipeline отличается от Scripted Pipeline?**

**Ответ:**

|**Declarative**|**Scripted**|
|---|---|
|Простой синтаксис (более строгий).|Гибкий (полный Groovy-код).|
|Подходит для большинства сценариев.|Для сложной логики.|

---

### **5. Что такое джоба?**
Jenkins Jobs — это **набор задач, которые выполняются последовательно, как определено пользователем**. Любая автоматизация, реализованная в Jenkins, — это Jenkins Job.


---

### **6. Что такое Webhook в Jenkins?**
**способов взаимодействия веб-приложений. вебхуки позволяют отправлять данные в режиме реального времени из одного приложения в другое при возникновении определённого события**.

---

### **7. Что такое Jenkins Agent?**

**Ответ:**  
Агент — это **удаленная машина**, которая выполняет задачи Jenkins.

- **Master** — управляет заданиями.
    
- **Agent** — выполняет их (может быть Docker, Kubernetes, VM).
    

---

### **8. Как добавить секреты (Secrets) в Jenkins?**

**Ответ:**

1. **Manage Jenkins → Credentials → System → Global Credentials**.
    
2. Добавить:
    
    - Логин/пароль.
        
    - SSH-ключи.
        
    - Токены (GitHub, Docker Hub).
        

---

### **10. Как развернуть приложение в Kubernetes через Jenkins?**

**Ответ:**

1. Установить **Kubernetes CLI (kubectl)**.

    stage('Deploy') {
        steps {
            sh 'kubectl apply -f k8s/deployment.yaml'
        }
    }
    

---

### **11. Что такое Slack?**
 Slack — это ==корпоративный мессенджер, который интегрируется с Jenkins для автоматического уведомления о статусе сборок==
**Ответ:**

1. Установить плагин **Slack Notification**.
    
2. В `Jenkinsfile`:

    post {
        failure {
            slackSend channel: '#devops', message: "Build Failed: ${env.JOB_NAME}"
        }
    }
    

---

### **12. Что такое Shared Libraries в Jenkins?**

**Ответ:**  
Это **общий код на Groovy**, который можно переиспользовать в разных пайплайнах.  

### **13. Как сделать откат (Rollback) в Jenkins?**

**Ответ:**

1. Для Kubernetes:
    stage('Rollback') {
        steps {
            sh 'kubectl rollout undo deployment/my-app'
        }
    }
    

---

### **14. Как настроить параллельные задачи в Jenkins?**

**Ответ:**  
В `Jenkinsfile`:

stage('Test') {
    parallel {
        stage('Unit Tests') {
            steps { sh 'mvn test' }
        }
        stage('Integration Tests') {
            steps { sh 'mvn verify' }
        }
    }
}

---

### **15. Что такое артефакты?**
- Артефакты — это неизменяемые файлы, которые создаются во время выполнения задач сборки в Jenkins, например, при сборке, тестировании или упаковке вашего кода.
    
- **Результат работы:**
    
    Они представляют собой выходные данные вашего рабочего процесса и являются важным продуктом, который команды используют для развертывания приложений.
    
- **Архивируются для хранения:**
    
    После создания артефакты архивируются в контроллере Jenkins, чтобы их можно было сохранить и использовать в дальнейшем.

---

### **16. Как запускать Jenkins-пайплайн по расписанию?**

**Ответ:**  
В `Jenkinsfile`:
triggers {
    cron('0 0 * * *')  // Каждый день в 00:00
}

---

### **17. Как мониторить Jenkins?**
**Ответ:**
- **Prometheus + Grafana** (метрики Jenkins).
- **Логи**: `/var/log/jenkins/jenkins.log`.
    

---

### **18. Как обновить Jenkins?**

**Ответ:**
1. Для **War-файла**:
    sudo systemctl stop jenkins
    wget http://updates.jenkins-ci.org/latest/jenkins.war
    sudo cp jenkins.war /usr/share/jenkins/
    sudo systemctl start jenkins
    

---

### **19. Как настроить Backup для Jenkins?**

**Ответ:**

1. **ThinBackup** (плагин).
    
2. Ручное копирование:
    tar -czvf jenkins_backup.tar.gz /var/lib/jenkins
    

---

### **20. Как решить проблему «No space left on device»?**

**Ответ:**

1. Очистить **workspace**:
    post {
        always {
            cleanWs()  // Удаляет workspace после сборки
        }
    }
    
2. Удалить старые сборки:  
    **Job → Configure → Discard old builds**.
    

---
