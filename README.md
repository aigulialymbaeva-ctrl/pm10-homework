[index.html](https://github.com/user-attachments/files/36328328/index.html)# pm10-homework
"ДЗ: Список задач и реализация функционала"
{
  "name": "pm10-homework",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "@react-oauth/google": "^0.12.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.1",
    "vite": "^5.0.0"
  }
}
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
});
<!DOCTYPE html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>ДЗ: Система управления студентами</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
import React from 'react';
import ReactDOM from 'react-dom/client';
import { GoogleOAuthProvider } from '@react-oauth/google';
import App from './App';

// Заглушка для Client ID (для ДЗ этого достаточно, чтобы кнопка отобразилась)
const GOOGLE_CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <GoogleOAuthProvider clientId={GOOGLE_CLIENT_ID}>
      <App />
    </GoogleOAuthProvider>
  </React.StrictMode>
);
import { useState } from 'react';
import Profile from './components/Profile';
import StudentsList from './components/StudentsList';
import AttendanceCounter from './components/AttendanceCounter';
import GoogleLogin from './components/GoogleLogin';
import './App.css';

function App() {
  const [user, setUser] = useState(null);
  const [activeTab, setActiveTab] = useState('profile');

  const handleGoogleLogin = (userData) => {
    setUser(userData);
  };

  const handleLogout = () => {
    setUser(null);
  };

  if (!user) {
    return <GoogleLogin onLogin={handleGoogleLogin} />;
  }

  return (
    <div className="app">
      <header className="header">
        <h1>Система управления студентами</h1>
        <div className="user-info">
          <span>Привет, {user.name}!</span>
          <button onClick={handleLogout} className="logout-btn">Выйти</button>
        </div>
      </header>

      <nav className="nav">
        <button className={activeTab === 'profile' ? 'active' : ''} onClick={() => setActiveTab('profile')}>Профиль</button>
        <button className={activeTab === 'students' ? 'active' : ''} onClick={() => setActiveTab('students')}>Студенты PM10</button>
        <button className={activeTab === 'attendance' ? 'active' : ''} onClick={() => setActiveTab('attendance')}>Посещаемость</button>
      </nav>

      <main className="content">
        {activeTab === 'profile' && <Profile user={user} />}
        {activeTab === 'students' && <StudentsList />}
        {activeTab === 'attendance' && <AttendanceCounter />}
      </main>
    </div>
  );
}

export default App;
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: #f5f7fa; color: #333; }
.app { min-height: 100vh; }
.header { background: #fff; padding: 20px 40px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); display: flex; justify-content: space-between; align-items: center; }
.header h1 { font-size: 24px; color: #2c3e50; }
.user-info { display: flex; align-items: center; gap: 15px; }
.logout-btn { padding: 8px 16px; background: #e74c3c; color: white; border: none; border-radius: 4px; cursor: pointer; }
.nav { background: #fff; padding: 15px 40px; display: flex; gap: 10px; border-bottom: 1px solid #e0e0e0; }
.nav button { padding: 10px 20px; background: transparent; border: 2px solid transparent; border-radius: 4px; cursor: pointer; color: #555; }
.nav button.active { background: #3498db; color: white; }
.content { padding: 40px; max-width: 1200px; margin: 0 auto; }
.login-container { min-height: 100vh; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
.login-box { background: white; padding: 40px; border-radius: 8px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); text-align: center; min-width: 400px; }
import { GoogleLogin } from '@react-oauth/google';

function GoogleLoginComponent({ onLogin }) {
  const handleSuccess = (credentialResponse) => {
    const token = credentialResponse.credential;
    const base64Url = token.split('.')[1];
    const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
    const jsonPayload = decodeURIComponent(atob(base64).split('').map(c => '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2)).join(''));
    const userData = JSON.parse(jsonPayload);
    
    onLogin({
      id: userData.sub,
      name: userData.name,
      email: userData.email,
      avatar: userData.picture
    });
  };

  return (
    <div className="login-container">
      <div className="login-box">
        <h2>Вход в систему</h2>
        <p style={{marginBottom: '20px', color: '#666'}}>Войдите через Google аккаунт</p>
        <GoogleLogin onSuccess={handleSuccess} onError={() => console.log('Ошибка')} theme="filled_blue" size="large" />
      </div>
    </div>
  );
}
export default GoogleLoginComponent;
import { useState } from 'react';
import DeleteAccountModal from './DeleteAccountModal';
import './Profile.css';

function Profile({ user }) {
  const [showDeleteModal, setShowDeleteModal] = useState(false);
  const [showPhoneDropdown, setShowPhoneDropdown] = useState(false);

  const profileData = {
    name: user.name,
    email: user.email,
    group: 'PM10',
    phone: '+7 (999) 123-45-67',
    additionalPhones: [
      { label: 'Рабочий', number: '+7 (999) 765-43-21' },
      { label: 'Домашний', number: '+7 (999) 111-22-33' }
    ],
    avatar: user.avatar || 'https://via.placeholder.com/150'
  };

  return (
    <div className="profile">
      <h2>Личные данные</h2>
      <div className="profile-card">
        <img src={profileData.avatar} alt="Аватар" className="profile-avatar" />
        <div className="profile-info">
          <div className="info-row"><span className="label">Имя:</span><span className="value">{profileData.name}</span></div>
          <div className="info-row"><span className="label">Email:</span><span className="value">{profileData.email}</span></div>
          <div className="info-row"><span className="label">Группа:</span><span className="value">{profileData.group}</span></div>
          
          <div className="info-row phone-row">
            <span className="label">Телефон:</span>
            <div className="phone-dropdown">
              <button className="phone-toggle" onClick={() => setShowPhoneDropdown(!showPhoneDropdown)}>
                <span>{profileData.phone}</span>
                <span className={`arrow ${showPhoneDropdown ? 'rotated' : ''}`}>▼</span>
              </button>
              {showPhoneDropdown && (
                <div className="dropdown-menu">
                  {profileData.additionalPhones.map((phone, index) => (
                    <div key={index} className="dropdown-item">
                      <span className="phone-label">{phone.label}:</span>
                      <span className="phone-number">{phone.number}</span>
                    </div>
                  ))}
                </div>
              )}
            </div>
          </div>
        </div>
      </div>
      <button className="delete-account-btn" onClick={() => setShowDeleteModal(true)}>Удалить аккаунт</button>
      {showDeleteModal && <DeleteAccountModal onConfirm={() => { alert('Аккаунт удален'); setShowDeleteModal(false); }} onCancel={() => setShowDeleteModal(false)} />}
    </div>
  );
}
export default Profile;
.profile { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.profile-card { display: flex; gap: 30px; margin-bottom: 30px; }
.profile-avatar { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; border: 3px solid #3498db; }
.profile-info { flex: 1; }
.info-row { display: flex; align-items: center; padding: 12px 0; border-bottom: 1px solid #f0f0f0; }
.info-row .label { font-weight: 600; color: #555; min-width: 120px; }
.phone-dropdown { position: relative; flex: 1; }
.phone-toggle { display: flex; align-items: center; justify-content: space-between; width: 100%; max-width: 300px; padding: 8px 12px; background: #f9f9f9; border: 1px solid #ddd; border-radius: 4px; cursor: pointer; }
.arrow { display: inline-block; margin-left: 10px; font-size: 10px; transition: transform 0.3s ease; }
.arrow.rotated { transform: rotate(180deg); } /* Задача 7: переворот стрелки */
.dropdown-menu { position: absolute; top: calc(100% + 5px); left: 0; background: white; border: 1px solid #ddd; border-radius: 4px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); min-width: 280px; z-index: 10; }
.dropdown-item { padding: 10px 15px; border-bottom: 1px solid #f0f0f0; display: flex; justify-content: space-between; }
.delete-account-btn { padding: 12px 24px; background: #e74c3c; color: white; border: none; border-rad
import './DeleteAccountModal.css';

function DeleteAccountModal({ onConfirm, onCancel }) {
  return (
    <div className="modal-overlay" onClick={onCancel}>
      <div className="modal" onClick={(e) => e.stopPropagation()}>
        <div className="modal-header"><h3>Удаление аккаунта</h3></div>
        <div className="modal-body">
          <div className="warning-icon">⚠️</div>
          <p className="warning-text"><strong>Внимание!</strong> После удаления аккаунта восстановить его будет <strong>невозможно</strong>.</p>
          <p>Все ваши данные будут удалены безвозвратно.</p>
          <p className="confirmation-text">Вы уверены, что хотите продолжить?</p>
        </div>
        <div className="modal-footer">
          <button className="btn-cancel" onClick={onCancel}>Отмена</button>
          <button className="btn-confirm" onClick={onConfirm}>Удалить аккаунт</button>
        </div>
      </div>
    </div>
  );
}
export default DeleteAccountModal;
.modal-overlay { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.6); display: flex; align-items: center; justify-content: center; z-index: 1000; }
.modal { background: white; border-radius: 8px; max-width: 500px; width: 90%; box-shadow: 0 10px 40px rgba(0,0,0,0.3); }
.modal-header { padding: 20px 25px; border-bottom: 1px solid #e0e0e0; }
.modal-body { padding: 25px; text-align: center; }
.warning-icon { font-size: 48px; margin-bottom: 15px; }
.warning-text { background: #fff3cd; border-left: 4px solid #ffc107; padding: 15px; text-align: left; color: #856404; margin-bottom: 15px; }
.modal-footer { padding: 15px 25px; border-top: 1px solid #e0e0e0; display: flex; justify-content: flex-end; gap: 10px; }
.btn-cancel, .btn-confirm { padding: 10px 20px; border: none; border-radius: 4px; cursor: pointer; }
.btn-cancel { background: #95a5a6; color: white; }
.btn-confirm { background: #e74c3c; color: white; }
import { useState, useEffect } from 'react';
import './StudentsList.css';

function StudentsList() {
  const [students, setStudents] = useState([]);

  useEffect(() => {
    // Задача 2: Имитация endpoint GET /api/students?group=PM10
    const mockData = [
      { id: 1, firstName: 'Иван', lastName: 'Иванов', email: 'ivanov@pm10.ru' },
      { id: 2, firstName: 'Петр', lastName: 'Петров', email: 'petrov@pm10.ru' },
      { id: 3, firstName: 'Анна', lastName: 'Сидорова', email: 'sidorova@pm10.ru' },
      { id: 4, firstName: 'Мария', lastName: 'Кузнецова', email: 'kuznetsova@pm10.ru' },
      { id: 5, firstName: 'Алексей', lastName: 'Смирнов', email: 'smirnov@pm10.ru' },
    ];
    
    // Задача 3: Сортировка списка студентов в алфавитном порядке (по фамилии)
    const sortedData = mockData.sort((a, b) => a.lastName.localeCompare(b.lastName, 'ru'));
    setStudents(sortedData);
  }, []);

  return (
    <div className="students-list">
      <h2>Студенты группы PM10</h2>
      <p className="students-count">Всего студентов: {students.length}</p>
      <table className="students-table">
        <thead>
          <tr><th>№</th><th>Фамилия</th><th>Имя</th><th>Email</th></tr>
        </thead>
        <tbody>
          {students.map((student, index) => (
            <tr key={student.id}>
              <td>{index + 1}</td>
              <td>{student.lastName}</td>
              <td>{student.firstName}</td>
              <td>{student.email}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
export default StudentsList;
.students-list { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.students-table { width: 100%; border-collapse: collapse; margin-top: 20px; }
.students-table th, .students-table td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #e0e0e0; }
.students-table th { background: #f5f7fa; font-weight: 600; color: #555; }
.students-table tr:hover { background: #f9f9f9; }
import { useState, useEffect } from 'react';
import './StudentsList.css';

function StudentsList() {
  const [students, setStudents] = useState([]);

  useEffect(() => {
    // Задача 2: Имитация endpoint GET /api/students?group=PM10
    const mockData = [
      { id: 1, firstName: 'Иван', lastName: 'Иванов', email: 'ivanov@pm10.ru' },
      { id: 2, firstName: 'Петр', lastName: 'Петров', email: 'petrov@pm10.ru' },
      { id: 3, firstName: 'Анна', lastName: 'Сидорова', email: 'sidorova@pm10.ru' },
      { id: 4, firstName: 'Мария', lastName: 'Кузнецова', email: 'kuznetsova@pm10.ru' },
      { id: 5, firstName: 'Алексей', lastName: 'Смирнов', email: 'smirnov@pm10.ru' },
    ];
    
    // Задача 3: Сортировка списка студентов в алфавитном порядке (по фамилии)
    const sortedData = mockData.sort((a, b) => a.lastName.localeCompare(b.lastName, 'ru'));
    setStudents(sortedData);
  }, []);

  return (
    <div className="students-list">
      <h2>Студенты группы PM10</h2>
      <p className="students-count">Всего студентов: {students.length}</p>
      <table className="students-table">
        <thead>
          <tr><th>№</th><th>Фамилия</th><th>Имя</th><th>Email</th></tr>
        </thead>
        <tbody>
          {students.map((student, index) => (
            <tr key={student.id}>
              <td>{index + 1}</td>
              <td>{student.lastName}</td>
              <td>{student.firstName}</td>
              <td>{student.email}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
export default StudentsList;
.students-list { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.students-table { width: 100%; border-collapse: collapse; margin-top: 20px; }
.students-table th, .students-table td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #e0e0e0; }
.students-table th { background: #f5f7fa; font-weight: 600; color: #555; }
.students-table tr:hover { background: #f9f9f9; }
import { useState, useEffect } from 'react';
import './AttendanceCounter.css';

function AttendanceCounter() {
  const [onlineCount, setOnlineCount] = useState(0);
  const [totalCount, setTotalCount] = useState(0);

  useEffect(() => {
    // Задача 4: Подсчет студентов, которые были на уроке онлайн
    const mockAttendance = [
      { studentId: 1, status: 'online', date: '2026-12-14' },
      { studentId: 2, status: 'online', date: '2026-12-14' },
      { studentId: 3, status: 'offline', date: '2026-12-14' },
      { studentId: 4, status: 'online', date: '2026-12-14' },
      { studentId: 5, status: 'absent', date: '2026-12-14' },
    ];
    
    const today = new Date().toISOString().split('T')[0];
    const onlineStudents = mockAttendance.filter(record => record.status === 'online' && record.date === today);
    
    setOnlineCount(onlineStudents.length);
    setTotalCount(mockAttendance.length);
  }, []);

  const percentage = totalCount > 0 ? Math.round((onlineCount / totalCount) * 100) : 0;

  return (
    <div className="attendance-counter">
      <h2>Посещаемость онлайн-урока</h2>
      <div className="counter-card">
        <div className="counter-main">
          <div className="counter-number">{onlineCount}</div>
          <div className="counter-label">студентов онлайн</div>
        </div>
        <div className="progress-bar">
          <div className="progress-fill" style={{ width: `${percentage}%` }}></div>
        </div>
      </div>
    </div>
  );
}
export default AttendanceCounter;
.attendance-counter { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.counter-card { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); padding: 30px; border-radius: 8px; color: white; text-align: center; margin-top: 20px; }
.counter-number { font-size: 80px; font-weight: bold; line-height: 1; margin-bottom: 10px; }
.progress-bar { background: rgba(255,255,255,0.2); height: 10px; border-radius: 5px; overflow: hidden; margin-top: 20px; }
.progress-fill { background: #2ecc71; height: 100%; transition: width 0.5s ease; }
