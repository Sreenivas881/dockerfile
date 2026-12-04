ARG version
FROM amazonlinux:2023
ARG course="ansible" \
    trainer="Sreenivas" \
    duration="190 hours"
ENV course=${course} \
    trainer=${trainer} \
    duration=${duration}
RUN echo "course: ${course}, trainer: ${trainer}, duration: ${duration} version: ${version}"
CMD ["sleep", "600"]