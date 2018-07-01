Welcome to the codespot wiki!

## Setting the stomp buffersize, timelimit, content size

`

	package com.codespot.socket.config;
	import org.springframework.context.annotation.Configuration;
	import org.springframework.messaging.simp.config.MessageBrokerRegistry;
	import org.springframework.web.socket.config.annotation.AbstractWebSocketMessageBrokerConfigurer;
	import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
	import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
	import org.springframework.web.socket.config.annotation.WebSocketTransportRegistration;

	@Configuration
	@EnableWebSocketMessageBroker
	public class AppWebSocketConfig extends AbstractWebSocketMessageBrokerConfigurer {
		public void registerStompEndpoints(StompEndpointRegistry registry) {
			registry.addEndpoint("/codespotQEP").withSockJS();
			registry.addEndpoint("/chat").withSockJS();
			registry.addEndpoint("/frEP").withSockJS();
		}

		@Override
		public void configureMessageBroker(MessageBrokerRegistry registry) {
			registry.enableSimpleBroker("/topic","/queue");
			registry.setApplicationDestinationPrefixes("/app");
		}
		
		@Override
		public void configureWebSocketTransport(WebSocketTransportRegistration registration) {
			registration.setMessageSizeLimit(200000);
			registration.setSendTimeLimit(20 * 10000);
			registration.setSendBufferSizeLimit(3* 512 * 1024); 
			
		}

	}
`