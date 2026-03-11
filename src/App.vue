<template>
  <BlogPost id="1" blogPostTitle="What is a muggle?" blogPostContent="A muggle is a person who like any magical ability."></BlogPost>
  <BlogPost id="1" blog-Post-Title="What is a muggle?" blog-Post-Content="A muggle is a person who like any magical ability."></BlogPost>
  <hr />
  <BlogPost :id="blogPostid" :blogPostTitle="blogPostTitle" :blogPostContent="blogPostContent"></BlogPost>
  <hr />
  <BlogPost v-for="post in posts" :key="post.id" :id="post.id" :blogPostTitle="post.blogPostTitle" :blogPostContent="post.blogPostContent"></BlogPost>
  <hr />
  <BlogPost v-for="post in posts" :key="post.id" v-bind="post"></BlogPost>
</template>

<script setup>
import { ref } from 'vue';
import BlogPost from './BlogPost.vue';


let blogPostid = ref(2)
let blogPostTitle = ref('Harry Potter and the Cursed Child')
let blogPostContent = ref('Adding to the earlier post')

let posts = ref([
  {
    id: 1,
    blogPostTitle: 'What is a muggle in HP world?',
    blogPostContent:
      'A muggle is a person who lacks any sort of magical ability...'
  },
  {
    id: 2,
    blogPostTitle:
      'HP and the Cursed Child Broadway production suspended until April',
    blogPostContent:
      'Adding to the earlier post, the Broadway production of Harry Potter and the Cursed Child has been...'
  },
  {
    id: 3,
    blogPostTitle: 'Potter DIY: Make Your Own “Harry Potter Puppet Pal”',
    blogPostContent:
      'We all remember those iconic YouTube videos of Harry and the gang and probably couldn’t get “The Mysterious...'
  },
  {
    id: 4,
    blogPostTitle: 'Fan Project Brings Life to “Harry Potter” in Translation',
    blogPostContent:
      'It’s no secret that the Harry Potter series is a global phenomenon, having been translated into over 80 languages to date....'
  }
])
</script>

<style scoped></style>