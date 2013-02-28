# Client migration example

## Introduction

This document will outline a client simple migration from
mqttjs@0.1.8 to mqttjs@0.2.0.

## Original

    var mqtt = require('mqtt');

    mqtt.createClient(1883, 'localhost', function(err, client) {
      if (err) throw err;

      client.connect({keepalive:10000});

      client.on('connack', function(packet) {
        if (packet.returnCode !== 0) throw 'Connect error';

        client.subscribe({topic: 'example'});
        client.publish({topic: 'test', payload: 'test'});
      });

      client.on('publish', function(packet) {
        var t = packet.topic
          , p = packet.payload;

        console.log('topic: ' + t + ' payload: ' + p);
      });

      setInterval(client.pingreq.bind(client), 10000);
    });

## New API

    var mqtt = require('mqtt');

    var client = mqtt.createClient(1883, 'localhost', {
      keepalive: 10000
    });

    client.on('connect', function() {
      client.subscribe('example');
      client.publish('test', 'test');

      client.on('message', function(topic, message) {
        console.log('topic: ' + topic + ' payload: ' + message);
      });
    });
