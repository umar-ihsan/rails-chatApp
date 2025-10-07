# Rails Chat Application 💬

A real-time chat application built with Ruby on Rails 8.0, ActionCable, and Semantic UI. Features instant messaging, user authentication, and a clean, responsive interface.

![Rails](https://img.shields.io/badge/Rails-8.0.2-red.svg)
![Ruby](https://img.shields.io/badge/Ruby-3.0+-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## ✨ Features

- 🔐 **Secure Authentication** - Username/password based login system
- ⚡ **Real-time Messaging** - Instant message delivery using ActionCable WebSockets
- 📱 **Responsive Design** - Clean UI built with Semantic UI framework
- 🔄 **Auto-scroll** - Automatically scrolls to newest messages
- 📊 **Performance Optimized** - Loads only the last 50 messages for optimal performance
- 🎯 **User-friendly** - WhatsApp-like message flow and interface
- 🔧 **Session Management** - Secure session handling and logout functionality

## 🛠️ Tech Stack

- **Backend**: Ruby on Rails 8.0.2
- **Database**: SQLite3
- **Real-time**: ActionCable (WebSockets)
- **Frontend**: Semantic UI, Stimulus.js, Turbo
- **Authentication**: bcrypt (has_secure_password)
- **Asset Pipeline**: Propshaft
- **Web Server**: Puma

## 🚀 Quick Start

### Prerequisites

- Ruby 3.0+ 
- Rails 8.0+
- Node.js (for asset compilation)
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/CCumari/Rails-ChatApp.git
   cd Rails-ChatApp/chatapp
   ```

2. **Install dependencies**
   ```bash
   bundle install
   ```

3. **Setup the database**
   ```bash
   rails db:create
   rails db:migrate
   rails db:seed
   ```

4. **Start the server**
   ```bash
   rails server
   ```

5. **Visit the application**
   Open your browser and navigate to `http://localhost:3000`

## 🧪 Testing Real-time Chat Functionality

To properly test the real-time chat features, follow these steps:

### Method 1: Multiple Browser Windows/Tabs
1. **Open two different browser windows** (or use different browsers like Chrome and Firefox)
2. Navigate to `http://localhost:3000` in both windows
3. **Login with different test users:**
   - Window 1: Login as `admin` with password `password123`
   - Window 2: Login as `john_doe` with password `password123`
4. **Start chatting:** Type a message in one window and press "Send"
5. **Observe real-time sync:** The message should instantly appear in both windows
6. **Test bidirectional messaging:** Send messages from both windows to see real-time communication

### Method 2: Incognito/Private Mode
1. **Open a regular browser window** and navigate to `http://localhost:3000`
2. **Open an incognito/private window** and navigate to the same URL
3. Login with different test users in each window
4. Test real-time messaging between the windows

### Method 3: Different Devices
1. **Find your computer's local IP address**
   ```bash
   # On Windows
   ipconfig
   
   # On macOS/Linux
   ifconfig
   ```
2. **Start the Rails server with host binding**
   ```bash
   rails server -b 0.0.0.0
   ```
3. **Access from different devices** using `http://YOUR_IP_ADDRESS:3000`
4. Login with different test users and test messaging

## 👤 Test Users

The application comes with pre-seeded test users:

| Username | Password | Role |
|----------|----------|------|
| `admin` | `password123` | Administrator |
| `john_doe` | `password123` | Regular User |
| `jane_smith` | `password123` | Regular User |

## 📁 Project Structure

```
app/
├── channels/          # ActionCable channels for real-time features
│   └── chat_room_channel.rb
├── controllers/       # Application controllers
│   ├── chat_controller.rb
│   ├── sessions_controller.rb
│   └── home_controller.rb
├── models/           # ActiveRecord models
│   ├── user.rb       # User authentication & associations
│   └── message.rb    # Chat messages
├── views/            # ERB templates
│   ├── chat/         # Chat interface
│   ├── sessions/     # Login/logout pages
│   └── layouts/      # Application layout
└── javascript/       # Frontend JavaScript
    └── channels/     # ActionCable client-side code

db/
├── migrate/          # Database migrations
└── seeds.rb         # Test data seeding

config/
├── routes.rb        # Application routes
├── cable.yml        # ActionCable configuration
└── database.yml     # Database configuration
```

## 🔧 Configuration

### ActionCable Configuration
The app uses ActionCable for real-time messaging. Configuration is in:
- `config/cable.yml` - Cable adapter settings
- `app/channels/application_cable/connection.rb` - Authentication
- `app/javascript/channels/chat_room_channel.js` - Client-side WebSocket handling

### Database
Uses SQLite3 for development. Database file is located at:
- `storage/development.sqlite3`

## 🚀 Deployment

### Using Kamal (Recommended)
```bash
# Setup Kamal deployment
kamal setup

# Deploy the application
kamal deploy
```

### Using Docker
```bash
# Build the image
docker build -t rails-chat .

# Run the container
docker run -p 3000:3000 rails-chat
```

### Traditional Deployment
For production deployment on services like Heroku, Railway, or DigitalOcean:

1. **Set environment variables:**
   ```
   RAILS_ENV=production
   SECRET_KEY_BASE=your_secret_key
   ```

2. **Use PostgreSQL in production:**
   Add to your Gemfile:
   ```ruby
   gem 'pg', '~> 1.1', group: :production
   ```

3. **Precompile assets:**
   ```bash
   rails assets:precompile
   ```

## 🧪 Running Tests

```bash
# Run the full test suite
rails test

# Run specific tests
rails test test/models/
rails test test/controllers/
rails test test/channels/
```

## 🐛 Troubleshooting

### Common Issues

1. **ActionCable not working:**
   - Check if WebSocket connections are allowed
   - Ensure proper CORS configuration for production
   - Verify ActionCable mount point in routes

2. **Messages not appearing in real-time:**
   - Check browser console for JavaScript errors
   - Verify user is properly authenticated
   - Ensure ActionCable connection is established

3. **Database issues:**
   ```bash
   # Reset the database
   rails db:drop db:create db:migrate db:seed
   ```

4. **Asset compilation errors:**
   ```bash
   # Clear asset cache
   rails assets:clobber
   rails assets:precompile
   ```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with Ruby on Rails 8.0
- UI components from Semantic UI
- Real-time functionality powered by ActionCable
- Authentication using bcrypt

---

**Happy Chatting! 💬✨**

For any issues or questions, please open an issue on GitHub or contact the maintainers.
