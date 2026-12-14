# Wrench-Wealth

import React, { useState, useEffect } from 'react';
import {
  View, Text, TextInput, ScrollView,
  TouchableOpacity, StyleSheet, SafeAreaView
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

export default function App() {
  const [tab, setTab] = useState('Home');
  const [income, setIncome] = useState('');
  const [saving, setSaving] = useState('');
  const [task, setTask] = useState('');
  const [skill, setSkill] = useState('');
  const [goal, setGoal] = useState('1000');

  const [data, setData] = useState({
    earnings: 0,
    savings: 0,
    expenses: 0,
    jobs: [],
    skills: []
  });

  useEffect(() => {
    AsyncStorage.getItem('wrenchData').then(saved => {
      if (saved) setData(JSON.parse(saved));
    });
  }, []);

  useEffect(() => {
    AsyncStorage.setItem('wrenchData', JSON.stringify(data));
  }, [data]);

  const addIncome = () => {
    const amount = Number(income);
    if (!amount || amount <= 0) return;
    setData(p => ({ ...p, earnings: p.earnings + amount }));
    setIncome('');
  };

  const addSavings = () => {
    const amount = Number(saving);
    if (!amount || amount <= 0) return;
    setData(p => ({ ...p, savings: p.savings + amount }));
    setSaving('');
  };

  const addJob = () => {
    if (!task.trim()) return;
    setData(p => ({
      ...p,
      jobs: [...p.jobs, {
        id: Date.now(),
        task,
        date: new Date().toLocaleDateString()
      }]
    }));
    setTask('');
  };

  const addSkill = () => {
    if (!skill.trim()) return;
    setData(p => ({
      ...p,
      skills: [...p.skills, skill.trim()]
    }));
    setSkill('');
  };

  const money = n => 'R' + n.toLocaleString('en-ZA');

  const progress = Math.min(
    100, Number(goal) > 0 ? data.savings / Number(goal) * 100 : 0
  );

  const Card = ({ title, value }) => (
    <View style={styles.card}>
      <Text style={styles.muted}>{title}</Text>
      <Text style={styles.number}>{value}</Text>
    </View>
  );

  return (
    <SafeAreaView style={styles.container}>
      <ScrollView contentContainerStyle={{padding:20}}>
        <Text style={styles.brand}>WRENCH<Text style={{color:'#D6A54A'}}> & </Text>WEALTH</Text>
        <Text style={styles.subtitle}>BUILD SKILLS. BUILD WEALTH.</Text>

        <View style={styles.hero}>
          <Text style={styles.muted}>YOUR TOTAL EARNINGS</Text>
          <Text style={styles.heroNumber}>{money(data.earnings)}</Text>
          <Text style={styles.muted}>Keep working. Keep progressing.</Text>
        </View>

        <View style={styles.navigation}>
          {['Home','Work','Money','Skills'].map(item => (
            <TouchableOpacity
              key={item}
              onPress={() => setTab(item)}
              style={[styles.navButton, tab === item && styles.active]}
            >
              <Text style={styles.navText}>{item}</Text>
            </TouchableOpacity>
          ))}
        </View>

        {tab === 'Home' && <>
          <Text style={styles.heading}>Your overview</Text>
          <View style={styles.grid}>
            <Card title="Earnings" value={money(data.earnings)} />
            <Card title="Savings" value={money(data.savings)} />
            <Card title="Jobs logged" value={data.jobs.length} />
            <Card title="Skills learned" value={data.skills.length} />
          </View>
          <Text style={styles.heading}>Recent activity</Text>
          {data.jobs.slice(-4).reverse().map(job => (
            <Text key={job.id} style={styles.listItem}>
              🔧 {job.task} · {job.date}
            </Text>
          ))}
          {data.jobs.length === 0 &&
            <Text style={styles.muted}>Your journey starts with your first job.</Text>}
        </>}

        {tab === 'Money' && <>
          <Text style={styles.heading}>Money management</Text>
          <Text style={styles.label}>Record earnings (R)</Text>
          <TextInput style={styles.input} keyboardType="numeric"
            value={income} onChangeText={setIncome} placeholder="Enter earnings" placeholderTextColor="#888"/>
          <TouchableOpacity style={styles.button} onPress={addIncome}>
            <Text style={styles.buttonText}>+ Add earnings</Text>
          </TouchableOpacity>

          <Text style={styles.label}>Record savings (R)</Text>
          <TextInput style={styles.input} keyboardType="numeric"
            value={saving} onChangeText={setSaving} placeholder="Enter savings" placeholderTextColor="#888"/>
          <TouchableOpacity style={styles.button} onPress={addSavings}>
            <Text style={styles.buttonText}>+ Add savings</Text>
          </TouchableOpacity>

          <Text style={styles.heading}>Savings goal</Text>
          <TextInput style={styles.input} keyboardType="numeric"
            value={goal} onChangeText={setGoal} placeholder="Savings target"/>
          <Text style={styles.number}>{money(data.savings)} / {money(Number(goal) || 0)}</Text>
          <View style={styles.progress}>
            <View style={[styles.fill, {width: `${progress}%`}]} />
          </View>
          <Text style={styles.muted}>{progress.toFixed(1)}% of your target reached</Text>
        </>}

        {tab === 'Work' && <>
          <Text style={styles.heading}>Daily mechanic log</Text>
          <Text style={styles.label}>What did you work on today?</Text>
          <TextInput style={styles.input} value={task}
            onChangeText={setTask} placeholder="e.g. Replaced brake pads"
            placeholderTextColor="#888"/>
          <TouchableOpacity style={styles.button} onPress={addJob}>
            <Text style={styles.buttonText}>+ Record work</Text>
          </TouchableOpacity>
          <Text style={styles.heading}>Work history</Text>
          {data.jobs.slice().reverse().map(job => (
            <View style={styles.entry} key={job.id}>
              <Text style={styles.white}>🔧 {job.task}</Text>
              <Text style={styles.muted}>{job.date}</Text>
            </View>
          ))}
        </>}

        {tab === 'Skills' && <>
          <Text style={styles.heading}>Mechanic development</Text>
          <Text style={styles.muted}>Every skill you learn takes you closer to becoming an independent mechanic.</Text>
          <TextInput style={styles.input} value={skill}
            onChangeText={setSkill} placeholder="e.g. Engine diagnostics"
            placeholderTextColor="#888"/>
          <TouchableOpacity style={styles.button} onPress={addSkill}>
            <Text style={styles.buttonText}>+ Add learned skill</Text>
          </TouchableOpacity>
          <Text style={styles.heading}>My skills</Text>
          {data.skills.map((s, i) => (
            <Text style={styles.listItem} key={i}>✓ {s}</Text>
          ))}
        </>}

        <Text style={styles.footer}>WRENCH & WEALTH • YOUR JOURNEY, YOUR LEGACY.</Text>
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container:{flex:1,backgroundColor:'#101311'},
  brand:{fontSize:27,fontWeight:'900',color:'#FFFFFF',letterSpacing:2},
  subtitle:{color:'#D6A54A',letterSpacing:3,fontSize:10,marginTop:5},
  hero:{backgroundColor:'#202720',padding:25,borderRadius:16,marginTop:25},
  heroNumber:{fontSize:35,fontWeight:'bold',color:'#D6A54A',marginVertical:12},
  muted:{color:'#A0A69F',fontSize:12},
  number:{color:'#D6A54A',fontWeight:'bold',fontSize:19,marginTop:8},
  navigation:{flexDirection:'row',justifyContent:'space-between',marginVertical:25},
  navButton:{padding:10,borderRadius:8,backgroundColor:'#242A25'},
  active:{backgroundColor:'#A77B35'},
  navText:{color:'#FFFFFF',fontSize:12},
  heading:{fontSize:19,fontWeight:'bold',color:'#FFFFFF',marginVertical:18},
  grid:{flexDirection:'row',flexWrap:'wrap',gap:10},
  card:{backgroundColor:'#202720',width:'48%',padding:15,borderRadius:12},
  label:{color:'#FFFFFF',marginTop:15,marginBottom:8},
  input:{backgroundColor:'#242A25',color:'#FFFFFF',padding:15,borderRadius:9,marginVertical:8},
  button:{backgroundColor:'#B68B46',padding:15,borderRadius:9,alignItems:'center',marginVertical:10},
  buttonText:{color:'#101311',fontWeight:'bold'},
  listItem:{color:'#FFFFFF',backgroundColor:'#202720',padding:15,borderRadius:9,marginVertical:5},
  entry:{backgroundColor:'#202720',padding:15,borderRadius:9,marginVertical:5},
  white:{color:'#FFFFFF',fontSize:14},
  progress:{height:10,backgroundColor:'#343B35',borderRadius:10,marginVertical:12,overflow:'hidden'},
  fill:{height:10,backgroundColor:'#D6A54A'},
  footer:{color:'#777F77',fontSize:9,textAlign:'center',marginTop:40,marginBottom:20}
});
