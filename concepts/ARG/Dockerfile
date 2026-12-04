ARG version
FROM almalinux:${version:-9}
ARG course="docker" \
    trainer="Pavan" \
    duration="3 days"
ENV course=${course} \
    trainer=${trainer} \
    version=${version}
RUN echo "Course is: ${course}, Trainer is: ${trainer}, Version is: ${version}"
CMD ["sleep", "300"]