# In-stone
Sisal media
instagram-clone/
├── backend/                    # Node.js + MongoDB
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   └── Comment.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── posts.js
│   │   └── upload.js
│   ├── middleware/
│   │   └── auth.js
│   ├── uploads/
│   ├── server.js
│   └── package.json
├── frontend/                   # React Native + Expo
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   │   ├── Header.js
│   │   │   │   ├── PostCard.js
│   │   │   │   └── LoadingSpinner.js
│   │   │   └── Feed/
│   │   │       └── FeedScreen.js
│   │   ├── screens/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginScreen.js
│   │   │   │   └── SignupScreen.js
│   │   │   ├── FeedScreen.js
│   │   │   ├── ProfileScreen.js
│   │   │   └── UploadScreen.js
│   │   ├── navigation/
│   │   │   ├── AppNavigator.js
│   │   │   └── AuthNavigator.js
│   │   ├── services/
│   │   │   ├── api.js
│   │   │   └── auth.js
│   │   ├── hooks/
│   │   │   └── useAuth.js
│   │   └── utils/
│   │       └── constants.js
│   ├── App.js
│   └── package.json
└── README.mdimport React, { useEffect, useState } from 'react';
import { StatusBar, View } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createStackNavigator } from '@react-navigation/stack';
import { onAuthStateChanged } from 'firebase/auth';
import { auth } from './src/services/firebase'; // We'll use Firebase initially for auth
import AuthNavigator from './src/navigation/AuthNavigator';
import AppNavigator from './src/navigation/AppNavigator';
import { useAuth } from './src/hooks/useAuth';
import LoadingSpinner from './src/components/common/LoadingSpinner';

const Stack = createStackNavigator();

export default function App() {
  const { user, loading } = useAuth();

  if (loading) {
    return <LoadingSpinner />;
  }

  return (
    <NavigationContainer>
      <StatusBar barStyle="light-content" backgroundColor="#000" />
      <Stack.Navigator screenOptions={{ headerShown: false }}>
        {user ? (
          <Stack.Screen name="Main" component={AppNavigator} />
        ) : (
          <Stack.Screen name="Auth" component={AuthNavigator} />
        )}
      </Stack.Navigator>
    </NavigationContainer>
  );
}import React, { useState, useEffect, useCallback } from 'react';
import {
  View,
  FlatList,
  TouchableOpacity,
  Text,
  Dimensions,
  Image,
  ActivityIndicator,
} from 'react-native';
import { Ionicons } from '@expo/vector-icons';
import PostCard from '../components/common/PostCard';
import { api } from '../services/api';

const { width } = Dimensions.get('window');
const POST_WIDTH = width;

export default function FeedScreen({ navigation }) {
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [refreshing, setRefreshing] = useState(false);
  const [loadingMore, setLoadingMore] = useState(false);

  const fetchPosts = useCallback(async (isRefresh = false) => {
    try {
      const action = isRefresh ? 'refresh' : 'load';
      setLoadingMore(action === 'load');
      
      const response = await api.get('/posts/feed');
      if (isRefresh) {
        setPosts(response.data);
      } else {
        setPosts(prev => [...prev, ...response.data]);
      }
    } catch (error) {
      console.error('Error fetching posts:', error);
    } finally {
      setLoading(false);
      setRefreshing(false);
      setLoadingMore(false);
    }
  }, []);

  useEffect(() => {
    fetchPosts(true);
  }, [fetchPosts]);

  const handleRefresh = () => {
    setRefreshing(true);
    fetchPosts(true);
  };

  const renderPost = ({ item, index }) => (
    <PostCard
      post={item}
      index={index}
      onPressComment={() => navigation.navigate('PostDetail', { postId: item._id })}
    />
  );

  const renderFooter = () => {
    if (!loadingMore) return null;
    return (
      <View className="py-8 items-center justify-center">
        <ActivityIndicator size="large" color="#fff" />
      </View>
    );
  };

  if (loading) {
    return (
      <View className="flex-1 bg-black justify-center items-center">
        <ActivityIndicator size="large" color="#fff" />
      </View>
    );
  }

  return (
    <View className="flex-1 bg-black">
      {/* Header */}
      <View className="flex-row items-center justify-between px-4 py-2 bg-black">
        <Text className="text-white text-2xl font-bold">Instagram</Text>
        <TouchableOpacity>
          <Ionicons name="ios-heart-outline" size={28} color="white" />
        </TouchableOpacity>
      </View>

      {/* Posts Feed */}
      <FlatList
        data={posts}
        renderItem={renderPost}
        keyExtractor={(item) => item._id}
        refreshing={refreshing}
        onRefresh={handleRefresh}
        onEndReached={() => !loadingMore && fetchPosts()}
        onEndReachedThreshold={0.1}
        ListFooterComponent={renderFooter}
        showsVerticalScrollIndicator={false}
        className="flex-1"
      />
    </View>
  );
}import React, { useState } from 'react';
import {
  View,
  Text,
  Image,
  TouchableOpacity,
  Dimensions,
} from 'react-native';
import { Ionicons } from '@expo/vector-icons';

const { width } = Dimensions.get('window');
const IMAGE_WIDTH = width;

export default function PostCard({ post, index }) {
  const [liked, setLiked] = useState(false);

  const toggleLike = () => {
    setLiked(!liked);
  };

  return (
    <View className="bg-black border-b border-gray-800">
      {/* Post Header */}
      <View className="flex-row items-center p-4">
        <Image
          source={{ uri: post.user.avatar || 'https://via.placeholder.com/40' }}
          className="w-10 h-10 rounded-full mr-3"
        />
        <Text className="text-white font-semibold text-lg">{post.user.username}</Text>
      </View>

      {/* Post Image */}
      <Image
        source={{ uri: post.image }}
        className="w-full h-[450px]"
        resizeMode="cover"
      />

      {/* Post Actions */}
      <View className="px-4 pt-2 pb-1">
        <View className="flex-row items-center justify-between">
          <View className="flex-row items-center">
            <TouchableOpacity onPress={toggleLike} className="mr-4">
              <Ionicons
                name={liked ? "heart" : "heart-outline"}
                size={28}
                color={liked ? "#ff375f" : "white"}
              />
            </TouchableOpacity>
            <TouchableOpacity className="mr-4">
              <Ionicons name="chatbubble-outline" size={28} color="white" />
            </TouchableOpacity>
            <TouchableOpacity>
              <Ionicons name="send-outline" size={28} color="white" />
            </TouchableOpacity>
          </View>
          <TouchableOpacity>
            <Ionicons name="bookmark-outline" size={24} color="white" />
          </TouchableOpacity>
        </View>
      </View>

      {/* Likes Count */}
      <View className="px-4 py-1">
        <Text className="text-white font-semibold text-base">
          {post.likesCount.toLocaleString()} likes
        </Text>
      </View>

      {/* Caption */}
      <View className="px-4 py-1">
        <Text className="text-white font-semibold text-base mb-1">
          {post.user.username}
        </Text>
        <Text className="text-white text-base">{post.caption}</Text>
      </View>

      {/* Comments Preview */}
      <View className="px-4 py-2">
        <TouchableOpacity className="pb-2">
          <Text className="text-gray-400 text-sm">View all {post.commentsCount} comments</Text>
        </TouchableOpacity>
        <Text className="text-gray-400 text-sm">2 HOURS AGO</Text>
      </View>
    </View>
  );
}{
  "dependencies": {
    "react-native": "*",
    "expo": "~50.0.0",
    "nativewind": "^2.0.11",
    "tailwindcss": "3.3.2",
    "@react-navigation/native": "^6.1.9",
    "@react-navigation/stack": "^6.3.20",
    "@expo/vector-icons": "^13.0.0",
    "react-native-image-picker": "^7.0.3",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "tailwindcss": "3.3.2",
    "nativewind": "^2.0.11"
  }
}/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./App.{js,jsx,ts,tsx}", "./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};# Frontend
cd frontend
npx expo install
npx expo start

# Backend (next part)
cd backend
npm install
npm start
